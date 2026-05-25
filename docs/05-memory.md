# Memory Architecture

The memory architecture is built around explicit lifetimes and fixed bounds.
General `malloc` and `free` should be limited to startup wiring or carefully
documented integration boundaries. Runtime subsystems should prefer arenas,
slabs, and bounded ring buffers.

## Memory Principles

- Put a limit on every queue, buffer, and pool.
- Allocate major memory domains at startup.
- Avoid unbounded dynamic allocation after initialization.
- Reset lifetimes in bulk.
- Keep ownership visible in function names and parameter types.
- Do not return pointers into temporary arenas unless the API name and docs make
  the lifetime obvious.
- Zero sensitive memory before reuse or release.

## Memory Domains

The process should define named memory domains:

- `process`: lifetime of the process.
- `profile`: lifetime of the loaded profile.
- `request`: lifetime of one CLI command, HTTP request, or logical operation.
- `view`: lifetime of one TUI view refresh.
- `render`: lifetime of one TUI frame.
- `worker`: lifetime of one worker thread.
- `telemetry`: bounded log and trace queues.

Each domain has a budget. Budget values belong in config constants and can be
tuned later with benchmarks.

## Arenas

Arenas are for temporary, linear lifetimes.

Use arenas for:

- HTTP request formatting.
- Header parsing scratch.
- HTML token text slices when a copy is explicitly needed.
- TUI render-frame scratch.
- CLI table formatting.
- Path construction before platform conversion.

Do not use arenas for:

- Objects with independent free order.
- Long-lived profile state unless the whole profile is reset together.
- OpenSSL objects that require library-specific cleanup.
- File descriptors, sockets, handles, or other OS resources.

Arena API expectations:

- Initialize from caller-provided backing memory.
- Align allocations.
- Return failure instead of silently wrapping.
- Reset in O(1).
- Optionally mark and rewind for nested temporary work.
- Track high-water usage in debug and telemetry builds.

## Slabs

Slabs are fixed-size object pools.

Use slabs for:

- Async operations.
- HTTP transactions.
- Parser states.
- TLS sessions.
- Telemetry events.
- TUI events.
- Cache write jobs.

Slab API expectations:

- Fixed capacity.
- O(1) allocate/free.
- Optional generation counters for stale handle detection.
- Debug poisoning on free.
- Double-free detection in debug builds.
- No implicit growth.

When a slab is exhausted, the subsystem returns backpressure or a clear error.
It does not fall back to heap allocation behind the caller's back.

## Ring Buffers

SPSC ring buffers are for single-producer/single-consumer handoff.

Use ring buffers for:

- Socket byte ingress.
- TLS decrypted byte emission.
- Parser token events.
- Worker-to-UI events.
- Telemetry queueing.

Rules:

- One producer and one consumer only.
- Capacity is power-of-two or otherwise documented.
- Full and empty states are unambiguous.
- Memory ordering is explicit where atomics are used.
- Element ownership transfers at push/pop boundaries.
- Payloads should be fixed-size or refer to stable memory with clear lifetime.

Ring buffers should not become generic message buses with unclear ownership.

## Startup Allocation

Startup should allocate or reserve:

- Error stacks per thread.
- Arena backing stores.
- Slab backing stores.
- Ring buffer storage.
- TUI screen buffers sized to a maximum supported terminal.
- Network operation pools.
- Telemetry queues.

The project may use OS virtual memory reservation to create bounded regions
without physically committing all pages. The public design remains fixed-budget
even when the OS lazily backs pages.

## OpenSSL Allocation

OpenSSL owns some internal allocations. The initial design accepts this as an
integration boundary.

Rules:

- Wrap OpenSSL objects in project-owned lifecycle functions.
- Cleanup every OpenSSL object in the reverse order of initialization.
- Do not globally override OpenSSL allocators initially.
- Measure OpenSSL allocation behavior before considering allocator override.
- Never expose raw OpenSSL ownership across unrelated modules.

## Sensitive Memory

Sensitive data includes:

- Passwords.
- Session cookies.
- CSRF tokens.
- Encryption keys.
- Decrypted session blobs.

Rules:

- Store sensitive data in clearly named buffers.
- Keep sensitive lifetime short.
- Zero buffers before reuse or release.
- Do not log sensitive data.
- Do not include sensitive values in error stack context.
- Avoid copying sensitive data unless necessary.

## API Shape

Large objects should initialize in place:

```text
yav_result yav_arena_init(yav_arena *arena, void *memory, u32 size);
```

Avoid APIs that return large structures by value. For structures larger than
16 bytes, pass by pointer, usually `const` when not mutated.

## Tests

Required tests:

- Arena alignment.
- Arena reset behavior.
- Arena out-of-memory failure.
- Mark/rewind nesting.
- Slab allocate/free/reuse.
- Slab exhaustion.
- Slab double-free detection in debug mode.
- Ring buffer wraparound.
- Ring buffer full/empty distinction.
- SPSC handoff ordering.
- Sensitive zeroing helpers.

