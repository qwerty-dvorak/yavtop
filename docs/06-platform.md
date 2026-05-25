# Platform Architecture

The platform layer hides OS-specific APIs behind stable C99 interfaces. It is
the only place where Linux and Windows differences should be visible.

Supported initial platforms:

- Linux.
- MinGW Windows.

Unsupported initially:

- macOS.
- BSD variants.
- MSVC-only Windows builds.

## Platform Modules

Public headers:

- `include/platform/term.h`
- `include/platform/async.h`
- `include/platform/fs.h`

Implementations:

- `src/platform/linux/term.c`
- `src/platform/linux/async.c`
- `src/platform/linux/fs.c`
- `src/platform/windows/term.c`
- `src/platform/windows/async.c`
- `src/platform/windows/fs.c`

## Terminal API

`platform/term.h` exposes:

- Raw mode enter.
- Raw mode leave.
- Terminal size query.
- ANSI/VT capability check.
- Restore-on-crash hook install.
- Terminal output flush primitives if needed.

Linux backend:

- Uses `termios`.
- Saves original terminal flags before mutation.
- Restores flags on exit.
- Uses `ioctl(TIOCGWINSZ)` for size.
- Checks whether file descriptors are TTYs.

Windows backend:

- Uses Console API.
- Enables virtual terminal processing for ANSI output.
- Saves original console modes.
- Restores console modes on exit.
- Handles UTF-16 console APIs internally where required.

The rest of the project should not directly call `tcsetattr`,
`GetConsoleMode`, or related APIs.

## Async API

`platform/async.h` exposes a proactor-style interface. The application submits
operations and later receives completions.

Operations:

- Non-blocking socket connect.
- Socket read.
- Socket write.
- File read.
- File write.
- File sync where needed.
- Timeout.
- Cancellation.
- Wakeup/event notification.

The wakeup primitive is required. Worker threads, signal handlers through a
safe handoff, timers, and platform backends need a way to interrupt the
foreground CLI/TUI loop when command state changes. The application must not
depend on polling sleeps for responsiveness.

Linux backend:

- Uses `io_uring` where available.
- Falls back only if a fallback is explicitly designed and tested.
- Maps submission queue entries to project operation IDs.
- Maps completion queue entries to bounded completion events.

Windows backend:

- Uses I/O Completion Ports.
- Maps `OVERLAPPED` operations to project operation IDs.
- Reports completions through the same public event shape as Linux.

The public async API must not expose `io_uring_sqe`, `io_uring_cqe`, IOCP
handles, or `OVERLAPPED` to application modules.

## Event Loop Integration

`platform/async` provides the OS-facing part of the event loop; it does not own
application state. CLI and TUI loops submit operations and drain completions in
bounded batches.

Required completion categories:

- Socket connect complete.
- Socket read complete.
- Socket write complete.
- File read complete.
- File write complete.
- Timer expired.
- Cancellation acknowledged.
- Wakeup posted.
- Platform error.

Drain rules:

- `yav_async_drain` returns at most the caller-provided completion count.
- A zero-completion drain is valid.
- Waiting for completions must accept a timeout or deadline.
- Wakeups must be level-safe enough that a posted worker event cannot be lost.
- Cancellation must eventually produce a completion or a documented final state.

Foreground loops use short waits. They wake for terminal input, timers, worker
events, output/log flush deadlines, cancellation, and async completions. Slow
network, storage, or telemetry work must not force the foreground loop into a
long blocking wait.

## Network Responsiveness Requirements

The platform layer must support network workers without pushing blocking calls
onto the foreground loop.

Network-related requirements:

- Non-blocking connect must complete through the async completion path.
- Socket reads and writes must be cancellable or bounded by timers.
- Timers must be precise enough for HTTP phase and idle timeouts.
- A worker must be able to stop reading a socket when downstream backpressure is
  active.
- DNS must be abstracted as non-blocking work or explicitly routed to a bounded
  resolver job; foreground blocking DNS is not allowed.

## Why Proactor, Not Callbacks Everywhere

The project should run at its own pace. External events are batched into
completion queues, then drained by owned loops. This keeps control flow
bounded, makes backpressure explicit, and avoids deep callback chains.

Callbacks may exist at module boundaries, but hot-path async completions should
prefer explicit event draining.

## Filesystem API

`platform/fs.h` exposes:

- File open/close/read/write wrappers where needed.
- Memory map and unmap.
- Atomic rename.
- Directory creation.
- Directory traversal if needed.
- Hardlink creation.
- Symlink creation on platforms where supported.
- File metadata query.
- Path normalization boundary.

Linux backend:

- POSIX file descriptors.
- `mmap`.
- `rename` or `renameat` semantics.
- Symlink support for profile references to CAS blobs.

Windows backend:

- Win32 handles.
- `CreateFileMapping` and `MapViewOfFile`.
- Atomic replace APIs where available.
- Hardlinks for profile references to CAS blobs.
- Symlinks only as optional capability because permissions vary.

## Path Normalization

Path normalization belongs in `storage/fs_utils` before platform-specific calls.

Responsibilities:

- Join path components safely.
- Reject path traversal.
- Normalize separators.
- Enforce maximum path lengths.
- Preserve profile directory isolation.
- Convert to platform representation at the boundary.

On Windows, UTF-16 conversion should happen in the platform layer. Higher
modules continue to use project-owned byte strings with documented encoding.

## Crash Restore

Terminal restore hooks are a platform responsibility, but TUI lifecycle owns
when they are installed.

Restore hooks must:

- Avoid heap allocation.
- Avoid logging systems that may be corrupted.
- Restore saved terminal/console mode.
- Use low-level writes for emergency messages if needed.
- Be idempotent.

## Tests

Required tests:

- Linux raw terminal enter/leave restores original state.
- Windows VT mode enable/restore restores original state.
- TTY detection controls mode dispatch.
- Terminal size query handles failures.
- `mmap`/`MapViewOfFile` abstraction maps and unmaps.
- Atomic rename replaces cache files safely.
- Symlink works on Linux.
- Hardlink works on Windows.
- Windows symlink fallback does not require admin privileges.
- Path normalization rejects traversal.
- Wakeup interrupts a waiting CLI/TUI event loop.
- Async drain returns bounded completion batches.
- Timer completion wakes network timeout handling.
- Cancellation produces final completion semantics.
