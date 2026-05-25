# Storage Architecture

Storage is split into profile state, text cache state, immutable CAS blobs, and
filesystem utilities. The main rule is isolation: profiles never share mutable
session files.

## Storage Modules

Files:

- `include/storage/profile/user.h`
- `src/storage/profile/user.c`
- `include/storage/profile/config.h`
- `src/storage/profile/config.c`
- `include/storage/cache/envelope.h`
- `src/storage/cache/envelope.c`
- `include/storage/cache/store.h`
- `src/storage/cache/store.c`
- `include/storage/cas/hash.h`
- `src/storage/cas/hash.c`
- `include/storage/cas/dedupe.h`
- `src/storage/cas/dedupe.c`
- `include/storage/fs_utils.h`
- `src/storage/fs_utils.c`

## Profile Isolation

Each profile owns:

- Human-readable config.
- Encrypted session state.
- Profile-specific cache metadata.
- Profile-specific references to immutable CAS blobs.
- Lock files if needed.

Profiles may share immutable CAS blobs but not mutable session or cache
metadata files.

## Directory Model

The exact paths should be platform-specific, but the logical model is:

```text
state/
|-- profiles/
|   |-- <profile_id>/
|   |   |-- config
|   |   |-- session.enc
|   |   |-- cache/
|   |   `-- files/
`-- cas/
    |-- sha256/
    |   |-- ab/
    |   |   `-- abcdef...
    `-- tmp/
```

The CAS is shared because blobs are immutable and named by content hash.

## Config vs Session

Profile config is separate from encrypted session state.

Config may contain:

- LMS base URL.
- Display name.
- Preferred output defaults.
- Cache TTL defaults.
- Non-sensitive profile settings.

Session state may contain:

- Cookies.
- CSRF tokens.
- Refresh tokens if applicable.
- Auth-specific encrypted metadata.

Session state is encrypted at rest using OpenSSL primitives.

## Cache Envelopes

Text caches use envelopes. An envelope records metadata and points to cached
content.

Envelope fields:

- URL.
- Profile ID.
- Created timestamp.
- Data collection timestamp.
- Last validated timestamp.
- TTL.
- Content length.
- Content hash.
- Validation flags.
- HTTP validators such as ETag or Last-Modified if available.
- Parser version if parsed output is cached.

TTL validation should be explicit:

- Fresh: serve from cache.
- Stale: fetch when network is allowed.
- Missing: fetch when network is allowed.
- Cache-only stale/missing: fail with a cache error.

Default cache TTL is 4 hours. When stale data is served, user-visible output
must include a stale marker and data collection time so automation and humans can
distinguish fresh data from reused cache.

## CAS

CAS stores immutable binary blobs named by SHA-256.

Rules:

- Hash streaming chunks.
- Never require whole-file reads to hash.
- Write new content to a temporary path first.
- Hash while streaming when possible.
- Atomically install by final hash path.
- Detect duplicates by final hash.
- Treat existing hash path as immutable.
- Verify size/hash when reusing suspicious or partial files.

Profile file folders reference CAS blobs:

- Linux: symlink to CAS blob.
- Windows: hardlink to CAS blob because symlink creation often requires
  Developer Mode or elevated privileges.

Hardlinks require the same volume. If a Windows hardlink cannot be created, the
fallback is to copy the CAS blob to the profile reference location and log a
warning. This preserves correctness but loses deduplication for that file.

## Atomic Writes

Mutable files should use atomic write protocol:

1. Write to temp file in same directory.
2. Flush file contents if needed.
3. Flush parent directory where supported.
4. Atomic rename/replace.
5. Verify metadata when required.

This applies to config, envelopes, and encrypted session files.

## Path Safety

`storage/fs_utils` owns path construction before platform calls:

- Reject `..` traversal.
- Reject absolute user-provided paths where not allowed.
- Enforce component length.
- Normalize separators.
- Keep profile ID in a safe encoded form.
- Avoid mixing profile and CAS mutable paths.

## Tests

Required tests:

- Profile config parsing.
- Profile ID path encoding.
- Session and config paths are distinct.
- Envelope TTL validation.
- Envelope stale/missing/fresh states.
- CAS SHA-256 naming.
- CAS duplicate detection.
- Streaming hash matches known SHA-256 values.
- Linux symlink reference creation.
- Windows hardlink reference creation.
- Hardlink fallback behavior.
- Atomic write leaves old file on failure.
- Path traversal rejected.
