# Build And Portability

The project remains a strict C99 xmake project targeting Linux and MinGW
Windows. Portability is designed at module boundaries rather than scattered
through application code.

## Build System

xmake owns:

- Target definition.
- C language mode.
- Include directories.
- Platform-specific source selection.
- OpenSSL linkage.
- Warning flags.
- Test targets.
- Benchmark targets.

The source tree should not require developers to manually choose platform files.
xmake should select Linux or Windows platform implementations based on target
platform.

## Language Mode

Rules:

- Use strict C99.
- Do not depend on C11-only language features in portable public APIs.
- If a compiler extension is required for a platform backend, isolate it behind
  the platform module.
- Keep public headers compatible with both Linux and MinGW Windows compilers.

## Warnings

Warnings should be strict from the start.

Target policy:

- Enable common warnings.
- Treat warnings as serious defects.
- Avoid warning suppression unless the suppression is documented near the build
  rule.
- Keep platform-specific warning differences inside xmake configuration.

The style rules are intended to make strict warnings practical: explicit casts,
explicit sizes, small scopes, and simple control flow.

## Dependency Policy

Required third-party dependency:

- OpenSSL.

Forbidden initial dependencies:

- ncurses.
- libcurl.
- readline.
- External TUI frameworks.
- General-purpose async frameworks.

Every proposed dependency must justify:

- Safety impact.
- Performance impact.
- Supply-chain impact.
- Linux support.
- MinGW Windows support.
- Build complexity.
- Long-term maintenance cost.

## Platform Selection

Linux:

- POSIX filesystem APIs.
- `termios`.
- ANSI terminal output.
- `io_uring` async backend.
- Symlinks for CAS references.
- `mmap`.

Windows:

- Win32 filesystem APIs.
- Console mode and VT processing.
- IOCP async backend.
- Hardlinks for CAS references.
- `CreateFileMapping` and `MapViewOfFile`.
- UTF-16 conversion in platform boundary.

## Avoiding Ifdef Spread

Allowed places for platform conditionals:

- xmake platform source selection.
- `src/platform/linux/*`.
- `src/platform/windows/*`.
- Small public constants when unavoidable.

Disallowed:

- TUI code branching on Win32 APIs directly.
- Storage code calling POSIX or Win32 path functions directly.
- Network code exposing backend-specific async details.
- Parser code containing platform branches.

## Build Targets

Future build targets should include:

- Main binary.
- Unit tests.
- Platform tests.
- Integration tests.
- Benchmarks.
- Sanitized debug builds where supported.

Tests that require OS capabilities should skip with clear messages rather than
pretending success.

## Release Modes

Debug:

- Assertions enabled.
- Extra invariant checks.
- Slab poisoning.
- Ring buffer validation.
- Error stack overflow diagnostics.
- Strict logging.

Release:

- Critical assertions remain where they protect correctness.
- Debug-only heavy checks may be removed if documented.
- Bounds remain enforced.
- Error handling remains complete.

## Generated Files

Generated files should not be required for ordinary builds unless generation is
part of a documented xmake step. The initial architecture should prefer plain C
and headers over generated code.

