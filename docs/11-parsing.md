# Parsing Architecture

Parsing is LMS-neutral at the lower layers. The first parser target is HTML,
because many LMS flows expose course, grade, assignment, and file information
through HTML pages even when API endpoints are unavailable or undocumented.

## Parser Module

Files:

- `include/parse/html.h`
- `src/parse/html.c`

The HTML module owns tokenization and low-level extraction. LMS-specific
interpretation should live in a future adapter layer, not in the HTML lexer.

## Design Goals

- Parse incrementally.
- Suspend and resume across fragmented buffers.
- Avoid allocation in the lexer hot path.
- Emit slices into stable input buffers where possible.
- Copy only when explicitly requested by a caller-owned arena.
- Keep parser states bounded.
- Reject malformed or excessive input predictably.

## Token Events

The lexer should emit events such as:

- Start tag.
- End tag.
- Attribute name.
- Attribute value.
- Text.
- Comment if needed.
- Error.
- End of input.

Events should contain slices into input buffers or copied data with explicit
arena ownership. The event shape must make lifetime clear.

## Suspend/Resume

HTML input may arrive through:

- Fragmented HTTP body slices.
- Cache mmap slices.
- Small test buffers.

The parser must preserve enough state to continue when the next slice arrives.
Examples:

- Inside tag name.
- Inside attribute name.
- Inside quoted attribute value.
- Inside entity.
- Inside text.

Parser state belongs in a slab when many parse jobs can exist concurrently.

## Bounds

The parser must cap:

- Tag name length.
- Attribute name length.
- Attribute value length.
- Number of attributes per tag.
- Text token length before chunking.
- Nesting depth if a higher parser tracks nesting.
- Total bytes per parse operation.

When a limit is exceeded, return a parse error. Do not allocate a larger buffer
opportunistically.

## LMS Adapter Boundary

The LMS-specific layer is intentionally abstract until a concrete LMS target,
auth flow, and endpoint model are chosen.

Future adapter responsibilities:

- Select which pages or endpoints to fetch.
- Interpret HTML tokens as courses, assignments, grades, files, and messages.
- Handle LMS-specific auth redirects.
- Normalize LMS-specific IDs.
- Convert parser events into domain records.

The adapter should depend on `parse/html`; `parse/html` should never depend on
the adapter.

## Cache Interaction

Parsers can read from:

- Network response streams.
- Cache content.
- Memory mapped cache files.

Parsed output cache should include a parser version in its metadata. If parser
logic changes, old parsed caches may be invalidated while raw text caches remain
usable.

## Tests

Required tests:

- Start/end tag tokenization.
- Attribute parsing.
- Quoted and unquoted attribute values if supported.
- Text tokenization.
- Partial tag split across buffers.
- Partial attribute split across buffers.
- Suspend/resume behavior.
- Bound violations.
- Malformed HTML recovery policy.
- Zero-allocation hot path.

