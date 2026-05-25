# Network Architecture

The network stack is implemented directly in C99 with OS sockets and OpenSSL.
It does not use libcurl. The stack is split into socket, TLS, and HTTP modules
so each layer owns one protocol boundary.

Network work is never performed on the foreground CLI or TUI loop. Requests are
submitted as cancellable jobs to the network coordinator, assigned to bounded
network workers, and reported back through events. This rule is required for
both interactive responsiveness and headless CLI cancellation.

## Layers

Socket layer:

- DNS/connect policy if added to the platform boundary.
- Non-blocking connect.
- Non-blocking read/write.
- Socket error mapping.
- Byte ingress and egress buffers.

TLS layer:

- OpenSSL `SSL *` lifecycle.
- Memory BIO lifecycle.
- TLS handshake state.
- `SSL_ERROR_WANT_READ` and `SSL_ERROR_WANT_WRITE` routing.
- Encrypted/decrypted byte flow.
- Certificate verification policy.

HTTP layer:

- Request formatting.
- Response status parsing.
- Header slicing.
- Body slicing.
- Transfer framing.
- Content length validation.
- Redirect policy if supported.

Network coordinator:

- Owns global, per-host, per-command, and per-profile transaction limits.
- Assigns HTTP transactions to network workers.
- Starts connect, TLS, request, response, retry, timeout, and cancellation
  state machines.
- Routes progress and completion events to loader owners.
- Applies retry policy without blocking the foreground loop.

## Ownership

Each HTTP transaction owns:

- Request metadata.
- Socket operation handles.
- TLS state if HTTPS.
- Parser state.
- Response slice state.
- Completion destination.
- Cancellation token.
- Deadline and idle-time timer handles.

Large response bodies should not be copied by default. The HTTP layer should
emit slices that reference stable buffers or stream directly into storage.
Copies require explicit API calls and arena ownership.

Transaction ownership is sticky by default: one network worker owns a
transaction from assignment until its final event. If ownership must move, it
can move only at an explicit state boundary represented by an ownership-transfer
event. Shared mutable transaction state is not allowed.

## Worker Pool Threading Model

The network pool is fixed-size for the process. The recommended initial size is
`min(4, max(1, cpu_count))`, with config able to lower it for constrained
systems. Do not grow the pool automatically because a server is slow.

Thread count and HTTP concurrency are separate:

- Thread count limits local CPU scheduling and TLS state-machine work.
- Global transaction cap limits total socket and memory pressure.
- Per-host cap prevents one LMS host from consuming all request slots.
- Per-command cap prevents one screen or CLI command from starving other work.
- Per-profile cap protects shared session state and profile cache ownership.

Each network worker runs bounded state-machine ticks:

1. Drain assigned platform completions up to a budget.
2. Advance socket, TLS, and HTTP state machines until blocked or budgeted out.
3. Emit bounded progress, body-slice, and completion events.
4. Stop reading when downstream queues or storage writers are full.
5. Submit async socket operations and timers.
6. Check cancellation and timeout state before every new operation.

Forbidden behavior:

- Blocking DNS, connect, read, write, TLS handshake, or response-body read on
  the foreground loop.
- Writing directly from a network worker to CLI output, TUI render state,
  storage files, or telemetry sinks.
- Parsing entire response bodies in the network worker when a parser worker is
  required.
- Retrying immediately in a tight loop without yielding to the event loop.

DNS resolution must use a non-blocking platform abstraction or a dedicated
bounded resolver job. A blocking resolver call in the foreground loop is a
responsiveness bug.

## Fragmentation

Network input is fragmented by nature. Every layer must suspend and resume:

- Socket reads may return partial TLS records.
- TLS may produce partial plaintext.
- HTTP headers may cross buffer boundaries.
- Bodies may be streamed, chunked, or incomplete.
- Parser consumers may request backpressure.

No parser may assume it receives a full response in one contiguous allocation.

Fragmentation applies to event delivery too. Large body progress must be
reported as bounded chunks. Loader state changes should be coalesced when the
foreground loop is behind, but final completion, cancellation, timeout, and
error events must be delivered exactly once.

## TLS Memory BIO Flow

The TLS module uses Memory BIOs to decouple OpenSSL from OS socket operations.

Flow:

1. Socket encrypted bytes are written into the TLS input BIO.
2. `SSL_read` attempts to produce decrypted bytes.
3. If OpenSSL wants more encrypted bytes, the transaction asks socket for read.
4. If OpenSSL wants to write handshake data, bytes are drained from output BIO.
5. Socket write operations flush encrypted bytes.
6. Decrypted bytes are emitted to HTTP parser buffers.

This makes WANT_READ/WANT_WRITE explicit and compatible with both Linux
`io_uring` and Windows IOCP.

## HTTP Parser Scope

The HTTP module parses enough HTTP for the LMS client. It is not a general web
browser stack.

Initial scope:

- HTTP/1.1 request formatting.
- Status line parse.
- Header name/value slicing.
- Content-Length body framing.
- Chunked transfer decoding if needed by target LMS.
- Redirect handling if required by auth flow.
- Cookie header extraction delegated to auth/session design later.

Out of scope initially:

- HTTP/2.
- HTTP/3.
- WebSockets.
- Proxy auto-detection.
- Full browser cookie policy.

## Error Handling

Network failures return `yav_result` and push context:

- Socket creation/connect/read/write errors.
- TLS handshake failures.
- Certificate verification failures.
- Malformed HTTP status line.
- Header length overflow.
- Body length mismatch.
- Timeout.
- Cancellation.

Timeouts are operating errors, not assertions.

## Backpressure

Backpressure may occur at:

- Socket read buffer full.
- TLS decrypted ring full.
- HTTP parser event queue full.
- Storage writer queue full.
- TUI event queue full.

The transaction state machine must stop requesting more input when downstream
capacity is unavailable. Dropping bytes is not allowed.

Network must not lag unrelated process behavior. When backpressure occurs, the
worker should pause only the affected transaction or host queue. It must not
block the entire network pool, foreground input handling, output flushing,
loader cancellation, or terminal restoration.

Practical rules:

- Full UI progress queue: coalesce progress for that loader.
- Full parser queue: stop reading for that transaction.
- Full storage queue: stop body streaming for that transaction.
- Full telemetry queue: drop or coalesce non-critical telemetry by policy.
- Full final-result queue: treat as a controlled internal failure because final
  results cannot be discarded.

## Timeout Defaults

The default total HTTP timeout budget is 30 seconds. Lower-level timeout fields
such as DNS, connect, TLS, first byte, and body idle time must fit inside the
total budget. Command-specific or profile-specific config may override this
default, but no network operation should run without a bounded timeout.

Timeouts are event-loop timers. They should wake the owning loop and the network
worker rather than relying on blocking calls with long system timeouts.

## Loader Integration

Network requests are normally started by loader jobs. The loader owns the
user-visible state, while the network transaction owns socket/TLS/HTTP state.

Required loader-facing events:

- `queued`: request accepted but not assigned to a worker yet.
- `connecting`: socket connect started.
- `tls_handshake`: TLS negotiation active.
- `request_sent`: HTTP request bytes flushed.
- `first_byte`: response began.
- `body_progress`: bounded body chunk or byte-count update.
- `retry_wait`: retry scheduled after a failed attempt.
- `complete`: response accepted and handed to parser/storage/owner.
- `failed`: final network error.
- `cancelled`: worker cleanup completed.

CLI mode consumes these events to decide when stable output can be emitted and
which exit code to return. TUI mode consumes them to update loaders without
blocking rendering or input.

## Security

TLS rules:

- Verify certificates by default.
- Use secure defaults explicitly rather than relying on OpenSSL defaults.
- Disable obsolete protocol versions where OpenSSL supports policy control.
- Keep session secrets out of logs.
- Clear sensitive buffers when no longer needed.

HTTP rules:

- Cap header length.
- Cap number of headers.
- Cap redirect count.
- Cap body size per command type.
- Validate content length before allocating storage.

## Tests

Required tests:

- Socket error mapping.
- TLS Memory BIO partial records.
- WANT_READ/WANT_WRITE routing.
- HTTP status line parsing.
- Header slicing across fragmented buffers.
- Header length limit.
- Content-Length body framing.
- Cache writer receiving streamed body chunks.
- Timeout and cancellation state transitions.
- Network worker does not block CLI/TUI event loop during a slow response.
- Per-host transaction cap prevents starvation of unrelated requests.
- Backpressure pauses only the affected transaction.
- Loader receives exactly one final network event.
