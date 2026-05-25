# Feature Flags And Usage Sharing

The application supports feature flags for local checks, gated behavior, and
optional server-side allow/block policy. It also supports optional anonymous
usage statistics only when the end user explicitly opts in.

These systems must be modular because they cross many features but should not
couple those features together.

## Modules

Files:

- `include/feature/flags.h`
- `src/feature/flags.c`
- `include/feature/policy.h`
- `src/feature/policy.c`
- `include/telemetry/usage.h`
- `src/telemetry/usage.c`

## Feature Flag Types

Local flags:

- Loaded from built-in defaults, user config, profile config, and CLI overrides.
- Available offline.
- Deterministic for one process run.
- Used for checks, experimental behavior, or compatibility controls.

Server-side policy:

- Optional.
- Disabled by default until explicitly configured.
- Can allow or block features, commands, or LMS-specific integrations.
- Must be cached with a TTL.
- Must have a documented offline behavior.

Runtime capability flags:

- Derived from platform, terminal, filesystem, OpenSSL, and network capability
  detection.
- Not user preferences.
- Used to prevent invalid operations before they start.

## Server-Side Allow/Block Policy

Server-side policy can answer questions such as:

- Is this feature allowed for this app version?
- Is this LMS integration temporarily blocked?
- Is anonymous usage sharing enabled for this user? The local user opt-in still
  wins; server policy cannot force opt-in.
- Should a risky command require an extra confirmation in TUI?

Rules:

- Server-side policy is never required for basic CLI operation unless a command
  explicitly depends on it.
- User config can disable server-side policy checks.
- Policy responses must be signed or otherwise authenticated before they are
  trusted if this becomes security-sensitive.
- Cached policy must include `fetched_at`, `expires_at`, source URL, and policy
  version.
- Policy fetch failures must be logged with bounded detail.

Open decision:

- Should server-side policy fail open, fail closed, or use per-feature policy
  when the network is unavailable?

## Checks

Feature flags may gate checks such as:

- Strict config validation.
- Extra cache integrity verification.
- TLS policy strictness diagnostics.
- Experimental parser behavior.
- Verbose storage consistency checks.
- TUI input debugging.
- Network trace sampling.

Safety checks should default to enabled when disabling them can risk data
corruption or credential leakage.

## Anonymous Usage Statistics

Anonymous usage sharing is optional and disabled by default.

Rules:

- The user must explicitly opt in.
- The opt-in setting must be visible in config.
- The app must work fully when usage sharing is disabled.
- Usage telemetry must be redacted and aggregated where practical.
- No credentials, cookies, tokens, raw URLs with query strings, response bodies,
  local file paths, or profile names may be sent.
- The user must be able to disable usage sharing at any time.
- Usage events use bounded queues and flush timeouts.

Candidate events:

- App version.
- Platform family: Linux or Windows.
- Command category, not full arguments.
- Mode: CLI or TUI.
- Success/failure category.
- Duration buckets.
- Cache hit/miss/stale counts.
- Feature flag names that are enabled, excluding sensitive policy data.

Open decision:

- Should usage stats be written only to local logs first, or can they be sent to
  a remote endpoint in the first version after opt-in?

## Config Fields

Illustrative shape:

```text
[feature]
server_side_policy = false
policy_url = ""
policy_ttl_seconds = 14400
policy_offline = cached

[usage]
anonymous_stats = false
endpoint = ""
flush_timeout_ms = 2000
```

## Tests

Required tests:

- Feature flags merge in deterministic order.
- CLI overrides local feature flags for one invocation.
- Server-side policy disabled by default.
- Cached policy expires by TTL.
- Offline policy behavior is deterministic.
- Blocked feature fails before side effects.
- Allowed feature records an audit log.
- Anonymous usage stats disabled by default.
- Usage stats opt-in can be disabled.
- Usage payload redacts sensitive fields.
- Usage flush timeout is enforced.

