# CLI Architecture

The CLI is a first-class headless interface. It is not a debug path and not a
fallback UI. It is designed for pipelines, shell scripts, CI, and users who want
stable text output.

The CLI follows UNIX philosophy: do one command, write parseable output, return
a meaningful exit code, and compose cleanly with pipes, redirects, cron, and
other programs.

## CLI Modules

Files:

- `include/cli/flags.h`
- `src/cli/flags.c`
- `include/cli/headless.h`
- `src/cli/headless.c`

`flags` parses and validates command-line input. `headless` executes parsed
commands and writes non-interactive output.

Headless execution still uses an event loop. It does not enter raw terminal
mode or render progress UI, but it must remain responsive to cancellation,
timeouts, output failures, stdin readiness for declared stdin commands, and
worker completions.

## Output Rules

`stdout`:

- Successful command output only, unless runtime config routes normal output to
  another sink.
- ASCII-only by default.
- No ANSI escapes.
- No progress UI.
- No prompts.
- No logs by default.
- Stable field names and ordering.

`stderr`:

- Errors.
- Warnings.
- Diagnostic detail when requested.
- Progress only if a future flag explicitly enables it and `stderr` is a TTY.

Configured output routing may send normal command output to a file, append-only
file, null sink, or additional tee sink. The routing decision is made before
command execution so command modules do not know whether records are going to
stdout, a cron-captured file, or a configured path.

Default normal output is `stdout`. User config or CLI flags may change the
normal output sink for one command or as a profile/global default.

The CLI should be useful in commands like:

```text
yavtop courses | grep math
yavtop grades --format json > grades.json
yavtop files --course abc123 | xargs -n1 yavtop download --file
```

## Flag Parser

The parser is the source of truth for:

- Mode overrides.
- Output format.
- Profile selection.
- Cache policy overrides.
- Network timeout overrides.
- Output sink overrides.
- Log sink overrides.
- Color and no-color overrides.
- Verbosity.
- Command selection.
- Command operands.

Other modules receive a parsed config object. They do not inspect `argv`.

## Config Object

The parsed config should include:

- Requested mode: auto, cli, or tui.
- Command enum.
- Profile ID.
- Output format.
- Normal output sink policy.
- Log sink policy.
- Color policy.
- Custom CLI color palette when color is allowed.
- Cache policy.
- Network timeout values.
- Retry limits.
- Verbosity level.
- Whether stdin is expected.
- Whether destructive operations are confirmed by flags.

The config object should be immutable after parsing. Mutable command state
belongs in command execution state, not global config.

CLI flags override user config for that invocation only. User config supplies
defaults for cron-friendly behavior, such as writing command output to a
configured file while logs go to a separate file.

## Headless Event Loop

The CLI loop owns command lifecycle after flags and config have been resolved.
It runs bounded ticks until the command reaches a final result.

Each tick:

1. Drains bounded platform completions.
2. Drains bounded worker events from network, parser, storage, and telemetry.
3. Applies cancellation, timeout, sink failure, lock wait, and stdin events.
4. Advances command loaders.
5. Dispatches newly unblocked worker jobs.
6. Emits complete output records when stable data is available.
7. Flushes configured sinks with bounded timeout.

The CLI loop must not block inside a network request, parser, cache write, log
flush, or output sink write without a configured timeout. Slow network work
stays in network workers and reports through loader events.

Events that must interrupt ordinary work promptly:

- `SIGINT` or platform console cancel.
- Command timeout.
- Output sink failure.
- Log sink fatal failure when policy requires it.
- Lock wait timeout.
- Required stdin EOF or read error.
- Worker final failure.

If optional config reload is added later, it must also arrive as an event.
Modules must not re-read global config directly while a command is running.

## Loader Behavior

Every long-running command is represented by one or more loaders. A loader
combines cache, network, parser, and storage stages into a user-visible command
state without blocking the CLI loop.

CLI loader rules:

- Cache-only commands finish from cache or return a cache error.
- Refresh commands wait for required network and parser work before output.
- Auto-cache commands may output fresh cache immediately only when policy says
  the cache is valid.
- Stale output must include the stale marker and `collected_at`.
- Background refresh after emitting stale output is allowed only if the command
  explicitly documents that behavior; ordinary CLI commands should finish
  deterministically.
- Cancellation waits for workers to acknowledge cleanup, then exits with the
  mapped cancellation/internal result.

The CLI does not print spinner frames, progress bars, cursor movement, or
periodic loader messages by default. If progress output is added later, it must
go to a configured diagnostic sink and only when safe for scripts.

## ASCII Text Formats

Plain output should be easy to parse:

- One record per line when possible.
- Stable columns.
- Stable separators.
- Empty values represented consistently.
- No terminal-width wrapping.
- No localized date formats unless explicitly requested.
- Data derived from fetched or cached LMS state includes a collection timestamp
  such as `collected_at=HH:MM:SS`.
- Stale cached data includes an explicit stale marker.

JSON output should be compact and deterministic:

- Stable keys.
- Stable ordering where practical.
- ASCII escaping where needed.
- No comments.
- Newline at end.

Color is disabled by default whenever output is not a terminal, whenever
`no_color` is configured, or whenever `NO_COLOR` support is enabled later and
the variable is present. Custom CLI colors are semantic and apply only when
color is allowed.

## stdin

Some commands may intentionally read from stdin. Those commands must declare it
in flag parsing so mode dispatch knows not to start TUI.

Examples:

- Read IDs from stdin.
- Read a file list.
- Read credentials from a secure external helper later.

Implicit interactive prompts are not allowed in headless mode.

## Cron Behavior

Cron mode is not a separate boot mode. It is ordinary CLI mode with no TTY and
configuration suitable for automation.

Cron-safe commands must:

- Never prompt.
- Never require terminal size.
- Never emit ANSI escapes unless forced and routed away from machine parsers.
- Use stable exit codes.
- Support configured output files.
- Support configured log files.
- Respect lock policy to prevent overlapping jobs.
- Respect HTTP timeout and retry budgets.
- Finish without background workers left running.
- Respond to cancellation and lock timeouts through the headless event loop.

## Exit Code Mapping

Headless mode maps `yav_error_code` to process exit codes. This mapping belongs
near CLI command dispatch so scripts can depend on it.

Recommended mapping:

- Usage error: `2`.
- Profile/config error: `3`.
- Network error: `4`.
- Auth/session error: `5`.
- Storage/cache error: `6`.
- Terminal error: `7`.
- Internal controlled failure: `8`.

## Cache Policy Flags

Potential cache flags:

- `--cache=auto`: use valid cache, fetch stale/missing.
- `--cache=only`: fail on miss/stale.
- `--cache=refresh`: fetch regardless of cache.
- `--cache=off`: do not read or write cache.

Cache policy is parsed once and passed into storage/network orchestration.

## Tests

Required tests:

- Mode auto-detect dispatches to CLI when `stdout` is redirected.
- `--cli` forces CLI.
- TUI-only flags fail in CLI mode.
- Flag parser rejects ambiguous commands.
- Output contains no ANSI escapes.
- Output is ASCII-only.
- JSON output has stable keys.
- Output derived from LMS state includes `collected_at`.
- Stale cache output includes a stale marker.
- Configured output sink receives records.
- Configured log sink receives diagnostics.
- Logs and records are not mixed by default.
- Headless loop cancels an in-flight network loader on `SIGINT`.
- Slow network response does not block output/log timeout handling.
- Loader stale output includes stale marker and `collected_at`.
- Output sink failure interrupts command execution with a stable error.
- Usage errors return exit code `2`.
- Network failures map to exit code `4`.
