# UNIX And Cron Integration

The headless CLI should behave like a good UNIX tool. It should be predictable,
pipeable, scriptable, and safe to run unattended.

## UNIX Philosophy Rules

Rules:

- Do one requested command per invocation.
- Read from files, stdin, network, cache, and config only when asked or required
  by the command.
- Write normal command output to configured output sinks.
- Write diagnostics to configured log sinks.
- Use stable exit codes.
- Keep output parseable.
- Avoid hidden interactivity.
- Avoid terminal dependencies in CLI mode.
- Support composition with pipes and redirects.
- Make default behavior boring and deterministic.

## Cron Requirements

A cron-compatible invocation must:

- Work with no TTY.
- Never prompt.
- Respect total timeout budgets.
- Respect retry limits.
- Respect profile or global locks.
- Write normal output to configured path or stdout as configured.
- Write logs to configured path or stderr as configured.
- Avoid color by default.
- Exit nonzero on operating failure.
- Flush output and logs before exit within configured bounds.

Default total HTTP timeout for cron-compatible commands is 30 seconds unless
config or CLI flags override it.

## Example Cron Workflows

Daily grades snapshot:

```text
yavtop grades --format json
```

With config, this can write records to a configured JSON file and logs to a
configured append-only log file.

Pipeline workflow:

```text
yavtop courses --format text | awk '{ print $1 }'
```

The command must not emit logs or color on stdout by default.

Cache refresh workflow:

```text
yavtop sync --cache refresh
```

This should update caches and CAS while writing a concise summary to the normal
output sink and operational detail to log sinks.

## Lock Policy

Cron jobs can overlap. Lock policy prevents state corruption.

Options:

- `none`: no lock.
- `global`: one process for all profiles.
- `profile`: one process per profile.
- `command`: one process per profile and command.

Recommended default for cron is `profile`.

Lock failure policy:

- `fail`: exit with a lock-related storage/config error.
- `wait`: wait up to `lock_timeout_ms`.
- `skip`: exit success with a notice log and no normal records, if explicitly
  configured.

## Output Stability

Cron output should be stable across runs:

- Same command and same data produce same field names.
- Sorting is deterministic.
- Timestamps use explicit formats.
- Empty values are represented consistently.
- Stale cache markers are explicit when stale data is allowed.
- Any output based on fetched or cached LMS data exposes when the data was
  collected, such as `collected_at=HH:MM:SS` in text output or `collected_at` in
  JSON output.

## Environment

Cron often has a minimal environment.

Rules:

- Do not depend on interactive shell initialization.
- Resolve config paths deterministically.
- Allow explicit config path flag.
- Use absolute paths in recommended cron config.
- Do not assume `HOME` is present unless fallback behavior is documented.

## Failure Behavior

On failure:

- Return a nonzero exit code.
- Write concise error to log sink.
- Preserve error stack for verbose diagnostics.
- Do not write partial JSON unless the output format defines streaming records.
- Leave cache/session files in either old-valid or new-valid state.

## Tests

Required tests:

- Runs with no TTY.
- Runs with minimal environment.
- Configured output file is written.
- Configured log file is written.
- No color in cron-safe mode.
- Prompt-requiring command fails before doing network work.
- Overlap lock fails or waits according to config.
- Total timeout is enforced.
- Default total HTTP timeout is 30 seconds.
- Stale data output contains a stale marker and collection time.
- Partial output failure behavior is deterministic.
