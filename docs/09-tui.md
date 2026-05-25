# TUI Architecture

The TUI is a raw ANSI terminal interface. It uses no ncurses, readline, or TUI
framework. It owns terminal raw mode, rendering, input decoding, and interactive
state.

## TUI Modules

Files:

- `include/tui/engine.h`
- `src/tui/engine.c`
- `include/tui/input.h`
- `src/tui/input.c`
- `include/tui/theme.h`
- `src/tui/theme.c`

## Engine Responsibilities

The engine owns:

- TUI lifecycle.
- Terminal raw mode entry/exit.
- Front screen buffer.
- Back screen buffer.
- Render frame arena.
- View state.
- Event draining.
- Minimal diff generation.
- Cursor visibility and position.
- Shutdown transition.

The engine must be single-threaded. Background work sends events to the engine;
it does not mutate render state directly.

The engine is also the foreground event loop for interactive mode. It must keep
input, resize, cancellation, loader updates, and rendering moving even when
network, parser, storage, or telemetry workers are slow.

## Screen Buffers

The renderer maintains:

- Back buffer: desired frame.
- Front buffer: last frame believed to be on screen.

Render flow:

1. Clear render arena.
2. Build desired view into back buffer.
3. Diff back buffer against front buffer.
4. Emit ANSI sequences for changed cells/runs.
5. Swap or copy buffers.
6. Flush output.

Cells should include:

- Character.
- Foreground theme token.
- Background theme token.
- Style flags.

The first implementation may restrict to ASCII glyphs for consistency with the
CLI's ASCII-first direction. Wider Unicode support can be a later explicit
design.

## Diff Rules

Diff generation should:

- Batch adjacent cells with the same style.
- Avoid redundant cursor moves.
- Avoid repainting unchanged lines.
- Respect terminal size.
- Handle resize as a full redraw.
- Cap work per frame.

Benchmarks should measure diff cost by screen size.

## Input Decoder

The input module translates byte streams into logical keys.

It must handle:

- Printable ASCII.
- Control keys.
- Escape key.
- Arrow keys such as `ESC [ A`.
- Function keys where supported.
- Partial escape sequences.
- Timeouts that distinguish standalone Escape from a longer sequence.

Input decoding is a state machine. It must not block waiting indefinitely for
the rest of an escape sequence.

Example:

```text
0x1b          -> maybe escape
0x1b '['      -> CSI sequence
0x1b '[' 'A' -> KEY_UP
```

## Theme Module

The theme module maps semantic tokens to ANSI styles:

- Normal text.
- Muted text.
- Selected row.
- Error.
- Warning.
- Success.
- Progress.
- Header.
- Footer.

Application views should request semantic styles, not raw color codes. This
keeps color choices centralized and allows no-color or high-contrast modes
later.

## Event Model

TUI event inputs:

- Keyboard events.
- Resize events.
- Timer events.
- Network completion events.
- Parser completion events.
- Cache completion events.
- Telemetry state events if surfaced.

The TUI owns command dispatch from user input. Long-running work becomes worker
jobs and reports progress through bounded events.

## Event Loop Tick

The TUI loop runs bounded ticks:

1. Drain terminal input and decode keys up to a budget.
2. Drain platform async completions and worker events up to a budget.
3. Apply resize, cancellation, timeout, and shutdown events.
4. Advance loader state machines.
5. Dispatch newly unblocked worker jobs.
6. Mark views dirty when visible state changed.
7. Render at most one frame when dirty or when a timer requires it.
8. Wait for the next input, wakeup, timer, or async completion.

Rendering must not starve input or worker completions. Worker event draining
must not starve rendering. If any queue still has work after the tick budget is
exhausted, the loop posts a wakeup and continues later.

Event priority:

- Shutdown and terminal restore.
- User cancellation.
- Keyboard input and resize.
- Final loader results.
- Network/parser/storage progress.
- Render invalidation.
- Telemetry.

Progress events may be coalesced per loader. Final success, failure, timeout,
and cancellation events are not coalesced away.

## Loader Presentation

Visible screens should read loader state, not worker internals.

Loader phases:

- `idle`
- `queued`
- `cache_check`
- `fetching`
- `parsing`
- `writing_cache`
- `ready`
- `stale`
- `failed`
- `cancelled`

TUI loader rules:

- A stale cache result may be shown immediately when policy allows, with a clear
  stale indicator and `collected_at`.
- A refresh may continue in the background after stale data is shown.
- Network progress updates should be coalesced to avoid redraw storms.
- A loader owns the latest stable snapshot for a view; network workers never
  write into view state.
- Switching views cancels or detaches loaders according to the view's ownership
  policy.
- A final loader event invalidates the affected view and schedules a render
  tick.

## Terminal Safety

Startup:

- Verify `stdout` is a TTY.
- Verify terminal supports ANSI/VT.
- Save terminal state.
- Enter raw mode.
- Install restore hooks.
- Enter alternate screen if used.
- Hide cursor if needed.

Shutdown:

- Show cursor.
- Leave alternate screen if used.
- Restore terminal state.
- Flush output.
- Drain or cancel background jobs.
- Wait for final worker cleanup events only up to configured shutdown budget.

On failure during startup, cleanup all previous steps before returning.

## Tests

Required tests:

- Raw mode is not entered for CLI mode.
- Terminal restore runs after TUI startup failure.
- Input decoder handles partial escape sequences.
- Escape key timeout works.
- Arrow keys decode correctly.
- Resize triggers full redraw.
- Diff generation emits no output for identical buffers.
- Diff generation repaints changed runs only.
- Theme maps every semantic token.
- TUI input remains responsive while a network loader is in progress.
- Progress events are coalesced without dropping final loader result.
- Stale loader state renders stale marker and `collected_at`.
- Shutdown cancels active loaders and restores terminal state.
