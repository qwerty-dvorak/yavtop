# Public API Contracts

Public headers define contracts between modules. They should be small, stable,
and explicit about ownership, lifetime, failure behavior, and thread ownership.

This document uses pseudocode-style C declarations to describe shape. It is not
implementation code.

## Header Rules

Every public header should document:

- What the module owns.
- What the caller owns.
- Which memory lifetime applies to returned slices.
- Which thread may call the function.
- Whether the function can block.
- Which `yav_error_code` categories can be returned.
- Whether output parameters are modified on failure.

Public headers must not expose private platform types such as `io_uring_sqe`,
`OVERLAPPED`, raw terminal structs, or OpenSSL internals unless the module is
specifically the OpenSSL wrapper boundary.

## Result Contract

All fallible public functions should return `yav_result`.

Pattern:

```text
yav_result yav_module_action(yav_module *module, const yav_options *options);
```

Rules:

- Return success or failure only.
- Push an error frame before returning failure.
- Keep richer output in output parameters.
- Do not use `NULL` return values as the only failure signal.

## Initialization Contract

Large objects initialize in place.

Pattern:

```text
yav_result yav_type_init(yav_type *target, const yav_type_options *options);
void yav_type_deinit(yav_type *target);
```

Rules:

- `target` must be caller-owned stable memory.
- `options` is read-only and may point to startup memory.
- `deinit` is idempotent where practical.
- `deinit` must not fail for ordinary cleanup.
- If cleanup can fail in a meaningful way, provide a separate flush or close
  function that returns `yav_result`.

## Slices

The project should use explicit byte/string slice types rather than raw pointer
plus implicit null termination for data that may contain arbitrary bytes.

Slice contract:

- Pointer may be null only when length is zero.
- Length is explicit.
- Encoding is documented by the module.
- Ownership is documented as borrowed, arena-owned, slab-owned, or caller-owned.

HTTP and HTML parsing should prefer borrowed slices into stable buffers. CLI
formatting may copy into an arena when needed.

## Error Stack API

Expected API shape:

```text
yav_result yav_error_stack_init(void);
void yav_error_stack_clear(void);
void yav_error_push(yav_error_code code, const char *file, u32 line, const char *text);
void yav_error_push_system(yav_error_code code, const char *file, u32 line, u32 system_code, const char *text);
```

Rules:

- Thread-local.
- Fixed capacity.
- No heap allocation.
- Safe to call before other subsystems are initialized.

## Arena API

Expected API shape:

```text
yav_result yav_arena_init(yav_arena *arena, void *memory, u32 capacity_bytes);
void *yav_arena_alloc(yav_arena *arena, u32 size_bytes, u32 alignment_bytes);
void yav_arena_reset(yav_arena *arena);
yav_arena_mark yav_arena_mark_get(const yav_arena *arena);
void yav_arena_rewind(yav_arena *arena, yav_arena_mark mark);
```

Rules:

- Allocation failure is explicit.
- Alignment is explicit.
- Reset invalidates all arena allocations.
- Marks are valid only for the arena that produced them.

## Slab API

Expected API shape:

```text
yav_result yav_slab_init(yav_slab *slab, void *memory, u32 item_size, u32 item_count);
yav_result yav_slab_alloc(yav_slab *slab, void **item_out);
void yav_slab_free(yav_slab *slab, void *item);
```

Rules:

- Fixed item size.
- Fixed item count.
- No implicit growth.
- Debug builds detect double free and foreign pointers.

## Ring Buffer API

Expected API shape:

```text
yav_result yav_ring_init(yav_ring *ring, void *items, u32 item_size, u32 item_count);
yav_result yav_ring_push(yav_ring *ring, const void *item);
yav_result yav_ring_pop(yav_ring *ring, void *item_out);
```

Rules:

- SPSC only unless another API name says otherwise.
- Full and empty return distinct result codes or status values.
- Producer owns an item until push succeeds.
- Consumer owns an item after pop succeeds.

## Event Loop API

Expected API shape:

```text
yav_result yav_event_loop_init(yav_event_loop *loop, const yav_event_loop_options *options);
yav_result yav_event_loop_post(yav_event_loop *loop, const yav_event *event);
yav_result yav_event_loop_tick(yav_event_loop *loop, u32 budget_events, u32 timeout_ms);
void yav_event_loop_request_shutdown(yav_event_loop *loop);
void yav_event_loop_deinit(yav_event_loop *loop);
```

Rules:

- CLI and TUI own their foreground loop instances.
- Ticks are bounded by event count and timeout.
- Posting an event must wake a waiting loop.
- Cancellation, timeout, output failure, and worker final-result events have
  higher priority than progress and telemetry.
- Progress events may be coalesced when configured; final events may not.
- The event loop does not own worker state, render state, or command output
  state.

## Worker Pool API

Expected API shape:

```text
yav_result yav_worker_pool_init(yav_worker_pool *pool, const yav_worker_pool_options *options);
yav_result yav_worker_pool_submit(yav_worker_pool *pool, const yav_worker_job *job);
yav_result yav_worker_pool_cancel(yav_worker_pool *pool, yav_job_id job_id);
yav_result yav_worker_pool_drain_events(yav_worker_pool *pool, yav_event *events, u32 max_count, u32 *count_out);
void yav_worker_pool_deinit(yav_worker_pool *pool);
```

Rules:

- Pool size is fixed after initialization.
- Job submission is bounded and returns a queue-full result when capacity is
  exhausted.
- Workers report progress, completion, failure, and cancellation through events.
- Workers never mutate CLI output state, TUI render state, or global config.
- Network jobs are cancellable and carry timeout/deadline metadata.
- A final event is emitted exactly once for every accepted job.

## Platform Async API

Expected API shape:

```text
yav_result yav_async_init(yav_async *async, const yav_async_options *options);
yav_result yav_async_submit(yav_async *async, const yav_async_operation *operation);
yav_result yav_async_wait(yav_async *async, u32 timeout_ms);
yav_result yav_async_wakeup(yav_async *async);
yav_result yav_async_drain(yav_async *async, yav_async_completion *completions, u32 max_count, u32 *count_out);
void yav_async_deinit(yav_async *async);
```

Rules:

- Submit is non-blocking except for bounded platform overhead.
- Drain returns bounded completions.
- Wait accepts a bounded timeout.
- Wakeup interrupts a waiting foreground loop.
- Operation IDs are project IDs, not OS pointers.
- Cancellation has explicit completion semantics.

## Network API

Expected layers:

- `yav_socket_*` owns OS socket operations.
- `yav_tls_*` owns OpenSSL state and Memory BIO flow.
- `yav_http_*` owns request/response framing.

Rules:

- HTTP does not allocate response copies by default.
- TLS does not expose raw `SSL *` outside the TLS module.
- Socket errors are mapped to `yav_error_code`.
- Buffers have explicit ownership and capacity.
- Requests are submitted as cancellable jobs, not run synchronously on the
  foreground loop.
- Network workers emit loader-facing events for progress and final results.
- HTTP concurrency limits are explicit and separate from network thread count.

Expected coordinator shape:

```text
yav_result yav_net_coordinator_init(yav_net_coordinator *net, const yav_net_options *options);
yav_result yav_net_submit(yav_net_coordinator *net, const yav_http_request *request, yav_loader_id owner);
yav_result yav_net_cancel(yav_net_coordinator *net, yav_request_id request_id);
yav_result yav_net_drain_events(yav_net_coordinator *net, yav_event *events, u32 max_count, u32 *count_out);
void yav_net_coordinator_deinit(yav_net_coordinator *net);
```

## Storage API

Rules:

- Profile APIs require profile ID.
- Mutable profile files are never shared.
- CAS APIs accept streaming chunks.
- Cache envelope APIs validate TTL and metadata before content is trusted.
- Path APIs reject traversal before platform calls.

Expected shape:

```text
yav_result yav_cas_hash_init(yav_cas_hash *hash);
yav_result yav_cas_hash_update(yav_cas_hash *hash, yav_bytes bytes);
yav_result yav_cas_hash_finish(yav_cas_hash *hash, yav_sha256 *digest_out);
```

## TUI API

Rules:

- TUI engine can be started only after mode selection.
- Render state is single-thread-owned.
- Background events are copied through bounded queues.
- Input decoder accepts bytes and emits logical keys.

Expected shape:

```text
yav_result yav_tui_engine_run(yav_process *process);
yav_result yav_tui_input_decode(yav_tui_input *input, yav_bytes bytes, yav_tui_key_event *event_out);
```

## CLI API

Rules:

- Flags parse into immutable config.
- Headless execution writes command output to the configured normal output
  router, which defaults to `stdout`.
- Errors and diagnostics go to the configured log router, which defaults to
  `stderr`.

Expected shape:

```text
yav_result yav_cli_flags_parse(yav_cli_config *config_out, int argc, char **argv);
yav_result yav_cli_headless_run(const yav_process *process);
```

## Config API

Rules:

- Config loading is separate from schema validation.
- Config merge order is deterministic.
- CLI flags override user config.
- Profile config can override global defaults where allowed.
- Unknown keys fail in strict mode and warn in permissive mode if such mode is
  adopted.

Expected shape:

```text
yav_result yav_config_load(yav_config_document *document_out, yav_config_source source);
yav_result yav_config_validate(yav_runtime_config *config_out, const yav_config_document *document);
yav_result yav_config_merge(yav_runtime_config *target, const yav_runtime_config *override);
```

## Output Router API

Rules:

- Normal command output and telemetry logs are separate routes.
- Output sinks are configured before command execution.
- Command modules emit records, not stream-specific text.
- Formatters convert records to bytes.
- Routers write bytes to one or more sinks.
- Unsafe mixing of logs and normal records is rejected unless explicitly
  configured.

Expected shape:

```text
yav_result yav_output_router_init(yav_output_router *router, const yav_output_config *config);
yav_result yav_output_write_record(yav_output_router *router, const yav_record *record);
yav_result yav_output_flush(yav_output_router *router);
```

## Telemetry Sink API

Rules:

- Logger accepts POSIX/syslog-style levels.
- Multiple sinks are allowed.
- Each sink has its own level threshold.
- Slow sinks have bounded buffering and flush timeouts.

Expected shape:

```text
yav_result yav_log_router_init(yav_log_router *router, const yav_log_config *config);
yav_result yav_log_emit(yav_log_router *router, const yav_log_event *event);
yav_result yav_log_flush(yav_log_router *router, u32 timeout_ms);
```
