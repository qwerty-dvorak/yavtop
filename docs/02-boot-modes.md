# Boot Modes

`yavtop` has two application modes: headless CLI and raw ANSI TUI. They share
core services but have separate output contracts, input handling, and lifecycle
rules.

## Mode Selection

Mode selection happens exactly once during bootstrap.

Inputs:

- CLI flags.
- Whether `stdout` is a TTY.
- Whether `stdin` is a TTY.
- Whether the process is running in a supported terminal.
- Platform terminal capability checks.
- Environment overrides such as `NO_COLOR`, if adopted later.

Default behavior:

- If `stdout` is not a TTY, run headless CLI.
- If `stdout` is a TTY and no flag forces CLI, run TUI.
- If TUI is requested but terminal setup fails, fail before doing partial TUI
  output.
- If CLI is forced, never initialize raw terminal mode.
- If config routes normal CLI output away from `stdout`, mode detection still
  uses `stdout` to decide whether TUI output would be safe.

The key rule is simple: pipeable output wins. A command such as:

```text
yavtop grades > grades.txt
```

must produce clean ASCII text or JSON, never ANSI cursor movement or alternate
screen control sequences.

## Headless CLI Contract

The CLI mode is for scripts, pipes, CI, terminals, and automation.

Rules:

- Normal command output is ASCII-only by default, whether routed to `stdout` or
  a configured file sink.
- Output is non-interactive.
- No prompts may be written to `stdout`.
- Errors go to the configured log sink, defaulting to `stderr`.
- Machine-readable modes must have stable field names.
- Human-readable text must remain grep-friendly.
- No color, cursor movement, alternate screen, progress spinners, or raw input.
- Exit codes are part of the public API.
- Output ordering must be deterministic for the same inputs.

Allowed output formats:

- Plain text tables with ASCII separators.
- Line-oriented records.
- JSON when explicitly requested.
- Paths or IDs, one per line, for commands that are intended to feed other
  programs.

Disallowed in CLI mode:

- ANSI color escapes.
- Interactive selection menus.
- Password prompts on `stdout`.
- TUI progress bars.
- Terminal-size-dependent layout.

## TUI Contract

The TUI mode is for interactive terminals.

Rules:

- Enter raw mode only after mode selection.
- Register terminal restore hooks immediately after raw mode succeeds.
- Use raw ANSI escape sequences directly.
- Maintain front and back screen buffers.
- Emit minimal diffs rather than repainting the whole screen every frame.
- Decode input into logical events before application state sees it.
- Keep rendering single-threaded.
- Receive background work through bounded event queues.
- Leave terminal state clean on normal exit and best-effort crash paths.

The TUI may use color, cursor movement, alternate screen, mouse input if added
later, and live progress updates. None of those features may be required for CLI
commands.

## Shared Services

Both modes share:

- CLI flag parser.
- Profile config loader.
- Error system.
- Memory domains.
- Platform filesystem APIs.
- Network stack.
- HTML parser.
- Cache and CAS.
- Telemetry.

They do not share:

- Output formatting.
- Input handling.
- Terminal lifecycle.
- Progress reporting implementation.
- User interaction strategy.

## Dispatch Model

`main.c` should construct a process context and then call one of two top-level
functions:

```text
yav_cli_headless_run(&process);
yav_tui_engine_run(&process);
```

Both calls receive the same high-level process config, profile config, memory
domain handles, telemetry handles, and platform capabilities. Neither function
owns OpenSSL global cleanup or process-level teardown.

## Exit Codes

Exit codes should be documented and stable:

- `0`: success.
- `1`: ordinary command failure.
- `2`: CLI usage error.
- `3`: profile/config error.
- `4`: network error.
- `5`: authentication/session error.
- `6`: storage/cache error.
- `7`: terminal capability error.
- `8`: internal invariant failure converted to a controlled abort path.

Assertions may still abort the process for programmer errors. The exit-code
contract is for operating errors that can be handled.

## stdin Handling

`stdin` and `stdout` are independent:

- `stdout` controls whether TUI output is safe.
- `stdin` controls whether interactive input is available.

Examples:

- `yavtop grades`: TUI if `stdout` is a terminal.
- `yavtop grades > out.txt`: CLI because `stdout` is not a terminal.
- `cat ids.txt | yavtop fetch --stdin`: CLI because the command is explicitly
  consuming piped input.
- `yavtop --tui < input.txt`: fail early unless a future command explicitly
  supports scripted TUI input.

## Crash Safety

Terminal raw mode is risky because a crash can leave the user's terminal in a
bad state. The TUI startup path must:

- Save original terminal state before changing it.
- Install restore-on-exit hooks.
- Install best-effort signal/exception restore hooks.
- Avoid heap allocation in emergency restore paths.
- Keep the fallback error reporter independent of TUI rendering.

CLI mode does not install terminal raw-mode hooks because it never enters raw
mode.
