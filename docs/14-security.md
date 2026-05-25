# Security Architecture

The client handles credentials, session cookies, downloaded files, cache data,
and terminal state. Security rules must be present from the first implementation
because retrofitting them later tends to leave hidden state leaks.

## Credential And Session Handling

Sensitive values:

- Passwords.
- Cookies.
- CSRF tokens.
- OAuth tokens if introduced.
- Encryption keys.
- Decrypted session blobs.

Rules:

- Keep sensitive values out of logs.
- Keep sensitive values out of error stack context.
- Keep sensitive lifetimes short.
- Zero sensitive buffers before reuse or release.
- Encrypt session state at rest.
- Separate human-readable config from encrypted session state.
- Do not share mutable session files across profiles.

## Encryption At Rest

OpenSSL provides encryption primitives for session state.

The session storage design should include:

- Versioned envelope.
- KDF parameters if a password-derived key is used.
- Salt.
- Nonce/IV.
- Authentication tag if AEAD is used.
- Ciphertext length.
- Profile ID binding where practical.

Session decryption failures are auth/session errors, not parse errors.

## TLS

TLS policy:

- Verify certificates by default.
- Set OpenSSL options explicitly.
- Disable obsolete protocol versions where available.
- Validate hostnames.
- Treat certificate failures as security failures.
- Do not provide an insecure bypass without a clearly named dangerous flag and
  strong documentation.

## Filesystem Safety

Filesystem rules:

- Normalize paths before platform calls.
- Reject traversal.
- Use atomic writes for mutable state.
- Set restrictive permissions for session files.
- Avoid following untrusted symlinks for mutable profile files.
- Store immutable CAS blobs separately from mutable profile state.
- Validate hardlink/symlink targets when creating profile references.

## Downloaded Files

Downloaded LMS files may be untrusted.

Rules:

- Do not execute downloaded files.
- Store by content hash in CAS.
- Preserve original names as metadata or profile references only.
- Sanitize names before creating user-visible links.
- Avoid path traversal from server-provided names.
- Validate declared length against actual length.

## Terminal Safety

TUI raw mode is a security and usability boundary:

- Do not enter raw mode in CLI.
- Restore terminal state on exit.
- Do not echo secrets by default.
- Do not write secrets into screen buffers.
- Clear sensitive TUI input fields from render memory after use.

## Telemetry Privacy

Telemetry must redact:

- Authorization headers.
- Cookie headers.
- Token query parameters.
- Password fields.
- Session filenames if they contain profile-identifying secrets.

Debug modes may increase detail, but must not disable redaction by accident.

## Tests

Required tests:

- Session file is distinct from config file.
- Session encryption/decryption round trip.
- Wrong key fails cleanly.
- Sensitive buffers are zeroed.
- Logs redact sensitive fields.
- Error contexts reject or truncate sensitive data.
- Path traversal rejected.
- Download filename sanitization.
- TLS verification failure path.

