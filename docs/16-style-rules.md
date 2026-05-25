# C99 Style Rules

This project adopts C99-specific rules inspired by TigerBeetle's
`TIGER_STYLE.md`: https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md

The source guide prioritizes safety, performance, and developer experience, in
that order. These rules translate those points into this project's C99, xmake,
Linux, Windows, OpenSSL-only context.

## Priority Order

Every design and review decision uses this order:

1. Safety.
2. Performance.
3. Developer experience.

Readability is required, but readability alone is not enough. Code is readable
when it makes ownership, bounds, failure, and invariants clear.

## Simplicity

Simplicity is a design result, not a shortcut.

Rules:

- Prefer fewer moving parts only when safety and performance remain explicit.
- Avoid abstractions that hide ownership or failure.
- Keep public APIs small.
- Move complexity to the module that owns the domain.
- Explain why non-obvious choices exist.

## Technical Debt

The project should not knowingly accept defects in core architecture.

Rules:

- Do not merge known unbounded queues.
- Do not merge known terminal restore hazards.
- Do not merge known credential logging paths.
- Do not merge known whole-file assumptions in streaming code.
- Do not leave TODOs that hide correctness gaps in core paths.

Missing features are acceptable. Known broken foundations are not.

## Control Flow

Rules:

- Use simple explicit control flow.
- Avoid recursion.
- Bound all loops, queues, retries, and parser states.
- Event loops must document why they are intentionally unbounded and where each
  iteration's work is bounded.
- Split compound conditions when separate branches make cases clearer.
- Prefer positive invariants such as `index < count`.
- Avoid deep callback chains.

## Integer And Size Types

Rules:

- Use project typedefs over raw platform-dependent types in public APIs.
- Prefer explicit widths such as `u32`, `u64`, `i32`, and `i64`.
- Treat index, count, capacity, byte length, and screen cell count as distinct
  concepts even when they share an underlying type.
- Include units in names: `timeout_ms`, `length_bytes`, `row_count`.
- Check conversions between sizes explicitly.

## Assertions

Assertions are for programmer errors.

Rules:

- Assert function arguments where the contract requires non-null or bounded
  values.
- Assert return invariants.
- Assert structure invariants before and after important mutations.
- Pair assertions where possible, such as before writing a cache envelope and
  after reading it.
- Split compound assertions into separate assertions.
- Use compile-time assertions for type sizes, constants, and structure layout
  assumptions.
- Assert both valid space and invalid space when boundary bugs are likely.

Operating errors still return `yav_result`.

## Error Handling

Rules:

- Handle every error.
- Do not ignore return values.
- Preserve platform error values before another call can overwrite them.
- Add context at module boundaries.
- Keep error context fixed-capacity and non-sensitive.
- Prefer explicit failure over silent fallback.
- Pass explicit options to library calls instead of relying on defaults when the
  library exposes security, buffering, timeout, verification, or ownership
  choices.

## Memory

Rules:

- Allocate major memory domains at startup.
- Avoid general dynamic allocation after initialization.
- Use arenas for temporary lifetimes.
- Use slabs for fixed-size runtime objects.
- Use ring buffers for bounded handoff.
- Do not hide heap allocation behind convenience APIs.
- Initialize large structs in place through output pointers.
- Pass structures larger than 16 bytes by pointer.
- Zero sensitive memory before reuse or release.
- Watch for underfilled buffers that can leak previous contents through padding
  or unwritten bytes.
- Group resource acquisition and release visibly so leaks are easy to review.

OpenSSL internal allocation is an explicit integration boundary, not permission
for arbitrary project heap usage.

## Function Shape

Rules:

- Keep functions at or below 70 lines.
- Prefer a few parameters and simple return types.
- Keep control flow in the parent function when splitting helpers.
- Keep leaf helpers focused and preferably pure.
- Declare variables in the smallest useful scope.
- Calculate values close to where they are used.
- Avoid duplicated state and stale aliases.
- Ensure functions run to completion without hidden suspension points unless the
  function is explicitly an async state-machine step.

## Naming

Rules:

- Public identifiers use `yav_` or `YAV_`.
- Use `snake_case` for functions, variables, files, and directories.
- Do not abbreviate unless the abbreviation is universal in the domain.
- Use long options in scripts and docs, such as `--profile`, not `-p`.
- Put units and qualifiers at the end: `latency_ms_max`, not `max_latency_ms`.
- Use nouns for durable concepts: `profile`, `session`, `envelope`, `hash`.
- Do not overload names across modules.
- Related names should align conceptually and visually where practical.
- Callback parameters go last.

## File Ordering

Recommended `.c` order:

1. Includes.
2. Compile-time assertions.
3. Private constants.
4. Private types.
5. Private function declarations.
6. Public functions, with main entry first.
7. Private helpers in call order.

Recommended public header order:

1. Include guard.
2. Required standard includes.
3. Public constants.
4. Public types.
5. Public function declarations.

## Formatting

Rules:

- 4 spaces indentation.
- 100 column hard limit.
- Braces for multi-line `if`, `for`, `while`, and `switch` bodies.
- Single-line `if` is allowed only when the entire implication is clearer on
  one line, usually for assertions.
- Comments are sentences when they explain why.
- End-of-line comments should be short phrases.
- Keep code ASCII unless a file has a documented reason otherwise.

## Dependencies

Rules:

- OpenSSL is the only required third-party dependency initially.
- No ncurses.
- No libcurl.
- No readline.
- No external TUI framework.
- No dependency is added without documenting safety, performance, portability,
  and maintenance cost.

## Cache Invalidation

Rules:

- Do not duplicate mutable state unless one copy is clearly derived and
  invalidated immediately.
- Avoid aliases to mutable state that can outlive the check that justified them.
- Check values close to where they are used to avoid place-of-check to
  place-of-use drift.
- Include version fields in persistent formats whose interpretation can change.
- Treat stale cache state as an explicit state, not as a boolean accident.

## Off-By-One Rules

Rules:

- Name indexes, counts, capacities, and sizes distinctly.
- Convert index to count by adding one only at a documented boundary.
- Convert count to byte size by multiplying by element size only after overflow
  checks.
- Use helper functions for ceiling division, exact division, and alignment.
- Test boundary values: zero, one, capacity minus one, capacity, and capacity
  plus one.

## Tooling

Rules:

- xmake remains the build system.
- Linux and MinGW Windows are the only initial targets.
- Compiler warnings should be strict and treated seriously from day one.
- Tests and benchmarks should be available through documented xmake targets once
  implemented.
- Avoid shell-specific scripts for core workflows when a portable C or xmake
  solution is practical.

## Performance

Rules:

- Sketch network, disk, memory, and CPU costs during design.
- Optimize slow resources first, adjusted by frequency.
- Separate control plane from data plane.
- Batch where it reduces overhead without increasing latency unpredictably.
- Extract hot loops into standalone functions with primitive arguments.
- Avoid relying on the compiler to recover performance from unclear code.
- Benchmark before and after changing hot paths.

## External Events

Rules:

- Do not let external events drive arbitrary reentrant work.
- Batch completions from sockets, files, timers, and terminal input.
- Drain bounded work per loop iteration.
- Use backpressure instead of unbounded buffering.

## Comments And Documentation

Rules:

- Comments explain why and how, not what obvious code does.
- Test files should describe test goals and methodology.
- Public headers document ownership, lifetime, and failure behavior.
- Commit messages should explain why a change exists.

## C99 Adaptation Notes

TigerBeetle's style guide is written for Zig and TigerBeetle's own operational
needs. This project adapts the principles, not the exact language mechanics.

Examples:

- `zig fmt` becomes project formatting rules and future formatter choice.
- Zig options structs become C config structs for ambiguous argument groups.
- Zig compile-time checks become C static assertions where available or
  compatible fallback macros.
- Zig allocator discipline becomes startup memory domains, arenas, slabs, and
  explicit OpenSSL integration boundaries.
