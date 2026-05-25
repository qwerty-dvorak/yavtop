# Concurrency Architecture

Concurrency is organized around ownership, bounded queues, proactor
completions, and short event-loop ticks. The main/UI thread owns render state,
command dispatch, and CLI/TUI state transitions. Workers own network, parsing,
cache writes, and telemetry flushing.

No worker pool may be allowed to make the process feel stuck. Network requests,
loaders, parsing, storage, logging, and rendering communicate only through
bounded events and explicit backpressure so slow I/O cannot block input,
screen refresh, cancellation, or headless CLI output flushing.

## Thread Roles

Main/UI thread:

- Process bootstrap.
- CLI/TUI dispatch.
- TUI render state.
- TUI input handling.
- Command dispatch.
- Event draining.

Network workers:

- Socket operations.
- TLS state machines.
- HTTP transaction state.
- Network timeouts.

Network coordinator:

- Assigns HTTP transactions to network workers.
- Owns global network concurrency limits.
- Tracks per-host concurrency limits.
- Converts command requests into cancellable jobs.
- Routes completion, progress, and error events back to the owner loop.
- Does not perform blocking socket, TLS, DNS, or file work itself.

Parser workers:

- HTML tokenization.
- LMS adapter extraction when added.

Storage workers:

- Cache reads/writes.
- CAS hashing.
- Atomic file install.
- Profile session persistence.

Telemetry worker:

- Log flushing.
- Trace export formatting.
- Optional OTEL export.

Loader jobs:

- Represent user-visible fetch or refresh work.
- May combine cache read, network fetch, parse, and cache write stages.
- Emit state changes for `queued`, `cache_check`, `fetching`, `parsing`,
  `writing_cache`, `ready`, `stale`, `failed`, and `cancelled`.
- Never mutate CLI or TUI presentation state directly.

Loaders are orchestration state machines, not threads. They advance when worker
events arrive and may enqueue the next stage onto the appropriate worker pool.
This keeps user-facing load state accurate without letting one slow stage block
the event loop.

## Event Loop Contract

The process owns one foreground event loop per boot mode:

- CLI loop for headless command execution.
- TUI loop for interactive rendering and input.

Both loops follow the same bounded tick pattern:

1. Drain a bounded number of platform completions.
2. Drain a bounded number of worker events.
3. Apply cancellation, timeout, resize, signal, and config-change events.
4. Advance loader state machines.
5. Dispatch newly unblocked jobs to worker pools.
6. Flush bounded output/log work allowed for the mode.
7. Sleep or wait only until the next timer, wakeup, or async completion.

A tick must have a configured work budget. The loop must not drain an
unbounded queue, render indefinitely, parse inline, wait for a network request,
or flush a slow sink without a timeout. If more work remains, the loop schedules
another tick by posting a wakeup event.

Event priorities:

1. Shutdown and cancellation.
2. Terminal restore and fatal platform errors.
3. User input, resize, signal, and CLI state-change events.
4. Network timeout and completion events.
5. Loader state transitions.
6. Render invalidation or CLI output emission.
7. Progress and telemetry.

Progress and telemetry are coalesced under load. Cancellation, resize, terminal
restore, and final command results are not coalesced away.

## CLI Change Events

In headless CLI mode, "CLI changes" means changes that affect command
execution after startup. Examples:

- Cancellation from `SIGINT` or platform console control event.
- Output sink failure.
- Log sink failure.
- Timeout expiry.
- Retry backoff expiry.
- Lock wait expiry.
- Optional config reload signal if added later.
- Stdin readiness for commands that explicitly consume stdin.

The CLI loop must respond to these through the same event path as worker
completions. It must not block in a single synchronous request while waiting for
network, parser, or storage work. Long-running commands run as loader jobs and
finish when the loader emits a final result event.

CLI output stability still applies:

- Normal records are emitted only when command data is complete enough for the
  selected output format.
- Progress is not printed by default.
- Partial failures use stable exit codes.
- Cancellation returns a final cancelled result after workers have acknowledged
  cleanup.

## Worker Pool Model

Worker pools are fixed-size per process and configured before command
execution. They do not grow in response to remote slowness.

Recommended initial pools:

- Network pool: `min(4, max(1, cpu_count))` workers, capped by config.
- Parser pool: `max(1, cpu_count - 1)` workers for CPU-heavy parsing, capped
  by config.
- Storage pool: 1 or 2 workers, because cache writes and atomic installs are
  I/O-bound and must preserve profile ownership.
- Telemetry pool: 1 worker.

Network concurrency is controlled separately from thread count:

- Global in-flight HTTP transaction cap.
- Per-host in-flight transaction cap.
- Per-command in-flight transaction cap.
- Per-profile in-flight transaction cap when session state is shared.

Thread count limits CPU scheduling pressure. Transaction caps limit remote load,
socket count, memory consumption, and UI/event pressure. Do not use one as a
substitute for the other.

## Network Worker Threading

Network workers own transaction state from assignment until final event. A
transaction may move between workers only at explicit state boundaries and only
if ownership transfer is represented by an event. The simpler default is
sticky ownership: one transaction stays on one network worker.

Each network worker runs a bounded transaction loop:

1. Drain async completions assigned to the worker.
2. Advance TLS and HTTP state machines until they would block or exhaust budget.
3. Emit response slices, progress, or completion events to downstream queues.
4. Respect downstream backpressure before requesting more socket reads.
5. Submit new async reads, writes, connects, and timers.
6. Observe cancellation and timeout flags at every state boundary.

Rules:

- No blocking DNS, connect, read, write, TLS handshake, or body read on the
  foreground loop.
- No synchronous network fallback in CLI mode.
- No network worker may write directly to CLI output, TUI state, cache files, or
  logs.
- No network worker may monopolize CPU while decrypting, parsing headers, or
  streaming body chunks; it must yield after its budget and post a continuation
  event when needed.
- Large bodies stream to storage through bounded chunks rather than copying into
  UI or CLI memory.

DNS must either use a non-blocking platform resolver abstraction or a dedicated
bounded resolver job. It must not run as an unbounded blocking call on the
foreground loop.

## Loader Responsiveness

Every user-visible operation that can touch network, parser, or storage state
is modeled as a loader. A loader records:

- Current phase.
- Started-at timestamp.
- Last-progress timestamp.
- Deadline and timeout policy.
- Cancellation flag.
- Owning command or TUI view.
- Cache freshness metadata.
- Last stable data snapshot, when stale display is allowed.

Loader events are small and bounded. They carry identifiers and stable slices
or object references, not arbitrary response bodies.

Loader rules:

- A cache hit may complete without network.
- A stale cache hit may emit stale data immediately if policy allows, then
  continue refresh in the background only in TUI mode.
- Headless CLI mode must not return before required refresh work finishes
  unless the command explicitly allows stale output.
- Loaders must expose `collected_at` and stale state to output formatting.
- Loaders must cancel all outstanding worker jobs before emitting a final
  cancelled event.

## Ownership Rules

- Render state is owned by the UI thread.
- Socket state is owned by the network worker handling the transaction.
- Parser state is owned by the parser worker or the caller during synchronous
  parse.
- Cache write state is owned by the storage worker.
- Events transfer ownership of fixed payloads or stable references.
- No worker mutates TUI view state directly.

## Queues

Use SPSC queues where ownership is naturally single-producer/single-consumer:

- Network worker to UI thread.
- Parser worker to UI thread.
- Storage worker to UI thread.
- UI thread to network worker.
- UI thread to storage worker.
- Any thread to telemetry only if each producer gets a dedicated SPSC queue or a
  documented MPSC design is introduced.

Do not pretend an SPSC queue is safe for multiple producers.

## Atomics

Atomics are for:

- Queue indexes.
- Cancellation flags.
- Progress counters where exact event ordering is not required.
- Shutdown flags.

Atomics are not a replacement for ownership. If a structure has multiple fields
that must change together, it needs single-thread ownership or an explicit
synchronization design.

## Mutex Policy

No mutexes in hot paths unless there is a measured reason and a documented
bound.

Allowed uses:

- Startup initialization.
- Rare config reload if added.
- Platform APIs that require locks internally.
- Debug-only test harness coordination.

Every mutex must document:

- Owner.
- Protected data.
- Lock order.
- Maximum expected hold time.
- Whether it can be acquired from callbacks.

## Backpressure

Every queue has finite capacity. Full queues must be handled explicitly:

- Stop reading from socket.
- Stop submitting more parser work.
- Coalesce progress events.
- Drop non-critical telemetry according to policy.
- Return a clear failure for commands that cannot proceed.

Unbounded queue growth is not allowed.

## Cancellation

Cancellation is cooperative:

- UI sends cancel request.
- Worker observes cancellation at bounded checkpoints.
- Worker stops submitting new async work.
- Worker drains or cancels outstanding platform operations.
- Worker returns a final cancelled event.

Resources remain owned until the final event confirms cleanup.

## Tests

Required tests:

- Worker-to-UI event ordering.
- Queue full behavior.
- Cancellation during connect.
- Cancellation during TLS handshake.
- Cancellation during cache write.
- Progress coalescing.
- Shutdown drains or cancels outstanding jobs.
- No render state mutation from workers.
