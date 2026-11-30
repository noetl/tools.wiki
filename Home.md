# noetl-tools

Shared tool registry for the NoETL Rust runtime.  Hosts the concrete `Tool` implementations the [CLI][cli] and [worker][worker] dispatch through, plus the supporting auth resolver, template engine, and result envelope types.

## What this crate is

The **execution layer** of the Rust runtime split:

- [noetl-tools][crate-tools] (this crate) — concrete tool implementations.  Each tool ships a `ToolConfig` schema, an async `execute()` method, and a `ToolResult` envelope.
- [noetl-executor][crate-executor] — shared utilities + types the CLI and worker call into (template rendering, condition evaluation, capability validation, event envelope, tool dispatch bridge).
- [noetl-worker][crate-worker] — NATS pull consumer.
- [noetl (cli)][crate-cli] — local-mode runner + workspace member for `noetl-executor`.

The CLI and worker both depend on `noetl-tools` directly (alongside `noetl-executor`).  The dispatch flow:

```
noetl CLI's tree walker      worker's NATS pull loop
        │                            │
        └─── noetl-executor ─────────┘
                  │
                  └─── noetl-tools::ToolRegistry
                              │
                              ├── RhaiTool         ┐
                              ├── ShellTool        │
                              ├── HttpTool         │
                              ├── DuckdbTool       ├── concrete tool kinds
                              ├── PostgresTool     │
                              ├── SnowflakeTool    │
                              ├── TransferTool     │
                              ├── PythonTool       │
                              └── ScriptTool       ┘
```

## Tool kinds

| Tool | Source | Purpose |
|---|---|---|
| [`RhaiTool`][src-rhai] | `tools::rhai` | Embedded Rhai scripting; HTTP helpers, sleep, get_gcp_token, log/print/parse_json, hashing/HMAC/CSPRNG for one-time codes. See [RhaiTool](Rhai-Tool). |
| [`ShellTool`][src-shell] | `tools::shell` | Spawn shell commands; capture stdout/stderr/exit_code. |
| [`HttpTool`][src-http] | `tools::http` | Direct `reqwest` calls; JSON / form / binary bodies; GCP ADC bearer auth. |
| [`DuckdbTool`][src-duckdb] | `tools::duckdb` | In-process DuckDB query execution; SELECT returns `{columns, rows, row_count}`; non-SELECT returns `{affected_rows}`. |
| [`PostgresTool`][src-postgres] | `tools::postgres` | Connection-pooled PG; same envelope shape as DuckDB.  **v3.10.1**: the multi-statement splitter skips `--` line comments before scanning for `;`, so an apostrophe inside a comment no longer merges subsequent statements (was: "cannot insert multiple commands into a prepared statement" at setup time). |
| [`SnowflakeTool`][src-snowflake] | `tools::snowflake` | Snowflake SQL REST API (`/api/v2/statements`). Key-pair JWT auth (v3.9.0, bypasses MFA) or password auth. Session context (`warehouse`/`role`/`database`/`schema`) in the request body (v3.9.2).  See [Snowflake-Tool](https://github.com/noetl/tools/wiki/Snowflake-Tool). |
| [`NatsTool`][src-nats] | `tools::nats` | NATS JetStream / KV / Object Store operations (kv_get, kv_put, kv_delete, kv_keys, kv_purge, object_get, object_put, object_delete, object_list, object_info, js_publish, js_get_msg, js_stream_info).  No subscriptions per execution-model.md. |
| [`McpTool`][src-mcp] | `tools::mcp` | MCP (Model Context Protocol) JSON-RPC bridge: `tools/call`, `tools/list`, `health` probe, passthrough for other JSON-RPC methods.  Endpoint resolved from config or `NOETL_MCP_<SERVER>_ENDPOINT` env var.  SSE and plain-JSON response bodies both handled.  Added in 2.16.0. |
| [`TransferTool`][src-transfer] | `tools::transfer` | Database-to-database transfer.  Supported directions: postgres↔postgres, http→postgres, duckdb↔postgres, **snowflake↔postgres** (v3.10.0).  Credential aliases resolved by the worker on `source.auth`/`target.auth` before dispatch.  Modes: append / replace.  See [Transfer-Tool](https://github.com/noetl/tools/wiki/Transfer-Tool). |
| [`ProviderTool`][src-provider] | `tools::provider` | Cloud-provider operations (Google REST: Cloud Resource Manager v3 / Cloud Billing v1 / Service Usage v1) so provisioning + day-2 ops run as playbooks instead of `gcloud`/Terraform.  Action grammar `google.<service>.<resource>.<verb>`; plan (`dry_run`, default) vs apply; **idempotent GET-first converge** (re-run = no-op) for `folders.ensure` / `projects.ensure` / `services.enable` / `projects.link` / `*.iam.ensure_binding`; **bounded LRO polling** for folder/project create with a descriptive timeout + documented callback overflow path.  Explicit `auth:` required for mutations (no ambient ADC).  Added 3.21.0 (dry-run + reads); apply-mode + LRO in 3.22.0.  Runs in the worker AND `noetl exec --runtime local`.  See [Provider-Tool](https://github.com/noetl/tools/wiki/Provider-Tool). |
| [`AgentTool`][src-agent] | `tools::agent` | AI agent step (`kind: agent`): `framework: claude` (Messages API tool-use loop exposed turn-by-turn as `AgentSession`, host runs the tools) or `framework: claude-code` (headless `claude -p`, subscription billing).  Prompt caching, `thinking` / `effort`, max_tokens-truncation errors.  Added 4.1.0; cost controls 4.2.0.  See [AgentTool](https://github.com/noetl/tools/wiki/agent-tool). |
| [`PythonTool`][src-python] | `tools::python` | Spawn Python subprocesses (script execution). |
| [`ScriptTool`][src-script] | `tools::script` | Generic script-as-string execution. |
| [`ResultFetchTool`][src-resfetch] | `tools::result_fetch` | Playbook-step surface for explicit cross-step / cross-node fetches of a `noetl://execution/<eid>/result/<step>/<id>` URI.  Tries Arrow Flight (via [`noetl-arrow-flight-client`][crate-flight]) first, falls back to HTTP `GET /api/result/resolve`.  Output mirrors DuckDB / Postgres: `{data: {rows, columns, row_count}}`.  Added in 2.11.0; see [`agents/rules/execution-model.md`][exec-model] for the policy-vs-infrastructure boundary it sits on.  **2.12.0** — `derive_flight_endpoint` emits `http://` / `https://` instead of the broken `grpc://`.  **2.13.0 (R-2.3 Phase C2.3)** — adds `bearer_token` (keychain alias preferred per execution-model.md; literal fallback for back-compat with the postgres-tool pattern) + `tls_ca_path` playbook config fields.  **2.14.0 (R-2.3 Phase C2.4)** — adds `client_cert_path` + `client_key_path` for mTLS (worker-filesystem paths to the PEM pair the worker presents on the TLS handshake when the server is configured with `NOETL_FLIGHT_CLIENT_CA`).  Partial pair (cert without key, or vice versa) raises `FlightFetchError::Transport` at `build_flight_config` time so misconfigured playbooks fail fast.  All four auth fields independently opt-in; threaded into the Flight client via `FlightConfig::new().tls(FlightTlsConfig::new().ca_certificate(...).identity(cert, key)).auth(FlightAuth::bearer(...))`. |

## Supporting modules

| Module | Purpose |
|---|---|
| [`registry`][src-reg] | `ToolRegistry`, `Tool` trait, `ToolConfig`, `AuthConfig` + `AuthType` enum. |
| [`context`][src-ctx] | `ExecutionContext` — per-execution variable + secret + worker-id state.  `execution_id: i64` mirrors Python `noetl.event.execution_id`. |
| [`auth`][src-auth] | `AuthResolver` + concrete providers.  `GcpAuth` uses the `gcp_auth` crate; supports workload identity on GKE + gcloud fallback on dev hosts. |
| [`template`][src-tmpl] | `TemplateEngine` — `{{ workload.x }}` substitution; `render_value(json, ctx)` for nested templates.  **2.12.0** — `StepResultProxy` minijinja `Object` impl aliases `.result` back to the step dict (matches Python `noetl/core/dsl/render.py`'s `StepResultProxy` fall-through), so `{{ producer.result.reference.ref }}` resolves to `producer.reference.ref` when there's no real `result` key.  Cross-runtime parity — playbooks written for the Python worker work unchanged on the Rust worker.  Literal `result` keys still take precedence (Python convention). |
| [`result`][src-res] | `ToolResult` + `ToolStatus` (Success / Error / Timeout). |
| [`error`][src-err] | `ToolError` enum covering all tool-side failures. |
| [`arrow_codec`][src-arrow] | Apache Arrow encode/decode (R-2 data plane).  As of 2.10.0 also exposes `try_encode_tabular_json(value) -> Option<TabularEncoding>` for the worker's R-2.2 shm-cache fast path: detects DuckDB / Postgres / Snowflake `{columns, rows}` JSON (top-level or nested under `data`), infers per-column Arrow types (`Int64` / `Float64` / `Boolean` / `Utf8` with mixed-type fallback to Utf8), and encodes as a Feather V2 / IPC stream tagged with `ARROW_STREAM_MEDIA_TYPE = "application/vnd.apache.arrow.stream"` (mirrors Python's `noetl.core.storage.arrow_ipc.ARROW_STREAM_MEDIA_TYPE`). |

## Multi-tool steps (`task_sequence`)

A playbook step whose `tool:` value is a **list of named sub-tools** is dispatched through `tools::task_sequence::TaskSequenceTool`, which runs the sub-tools in order through a fresh registry and aggregates their results as a label-keyed map (`{label1: <data1>, label2: <data2>, ...}`).

Context sharing across sub-tools, in order of how it accumulates:

- **`set:`** on a sub-tool publishes rendered values into the running context for *later* sub-tools (forward-only).  The just-executed tool's own result data is available to its `set:` expressions as `{{ output.<field> }}`.
- **Sibling references** — a later sub-tool reads an earlier sibling's output directly by label: `{{ <label>.<field> }}`.  Each sub-tool's result is injected into the running context under its label as soon as it completes, so subsequent sub-tools (and a later python sub-tool's stdin `variables`) can reference it without any `set:` plumbing.  The result is exposed under both `{{ label.field }}` and `{{ label.data.field }}` — a synthetic `.data` self-reference is added when the result object lacks its own `data` key, matching the single-tool `build_context` shape.  **Added in 3.1.1** (noetl/ai-meta#87): before this, a sibling reference rendered empty, which was masked in quoted positions (`'{{ ... }}'` → valid `''`) but produced a `syntax error at or near ","` in unquoted numeric SQL positions.

The pipeline short-circuits on the first sub-tool failure (or a `spec.policy.rules` `do: fail`), returning the partial `labeled_results` with the failed task index.

## Pages

- **[Tool kinds overview](https://github.com/noetl/tools/wiki/tool-kinds-overview)** — per-tool config schema + result envelope reference.
- **[Consumers](https://github.com/noetl/tools/wiki/consumers)** — who calls into this crate and how (CLI tree walker via `noetl-executor::tools_bridge`, worker via `noetl-executor::dispatch_via_registry`).
- **[NatsTool](https://github.com/noetl/tools/wiki/nats-tool)** — KV / Object Store / JetStream-publish config reference + worked example.
- **[McpTool](https://github.com/noetl/tools/wiki/mcp-tool)** — MCP JSON-RPC bridge config reference + endpoint resolution + parity table vs the Python tool.
- **[AgentTool](https://github.com/noetl/tools/wiki/agent-tool)** — `kind: agent`: `AgentSession` turn loop, frameworks, config, guards.
- **[SnowflakeTool](https://github.com/noetl/tools/wiki/Snowflake-Tool)** — key-pair JWT auth + SQL REST API config + known API constraints (USE, multi-statement, User-Agent).
- **[TransferTool](https://github.com/noetl/tools/wiki/Transfer-Tool)** — database-to-database row transfer; supported directions, endpoint config shape, credential-alias resolution, Snowflake↔Postgres type coercion details.

## Versioning

Latest GitHub release: **[v4.7.3](https://github.com/noetl/tools/releases/tag/v4.7.3)** (2026-11-30, 7:53 AM PT). A parked `kind: playbook` await honors the step's `timeout:` instead of a hard 180 s deadline ([#125](https://github.com/noetl/tools/pull/125), fixes [#122](https://github.com/noetl/tools/issues/122)).

Currently published on crates.io as `noetl-tools = "3.10.1"`.  **3.10.1** ([tools#66](https://github.com/noetl/tools/pull/66)) fixes the multi-statement splitter in the Postgres tool: the splitter now skips `--` line comments before scanning for `;`, so an apostrophe inside a comment no longer consumes the trailing semicolon and merges subsequent statements — previously this produced "cannot insert multiple commands into a prepared statement" at runtime.  **3.10.0** ([tools#65](https://github.com/noetl/tools/pull/65)) implements the `(Snowflake,Postgres)` and `(Postgres,Snowflake)` transfer arms with credential-alias endpoint config (`#[serde(flatten)] extra`) and full type coercion (string-cell `::text::<udt>` casts, Snowflake-epoch timestamp → RFC3339).  **3.9.2** ([tools#64](https://github.com/noetl/tools/pull/64)) sets Snowflake session context in the request body + splits multi-statement `command:` on `;`.  **3.9.1** ([tools#63](https://github.com/noetl/tools/pull/63)) sets a `User-Agent` on the Snowflake HTTP client (required by the SQL API, code `391903`).  **3.9.0** ([tools#62](https://github.com/noetl/tools/pull/62)) adds key-pair JWT authentication for Snowflake, bypassing the password/MFA login path.  **3.8.0** ([tools#61](https://github.com/noetl/tools/pull/61)) extracts the shared `noetl-directives` crate.  **3.7.1** adds the `S3Backend` spool + cross-restart drain recovery helpers.  **3.5.0** adds `GcsBackend`.  **3.4.0** ships the store-and-forward spool engine.  **3.3.0** ships the header-directive engine + `build_source` factory.  **3.2.0** ships the bounded-drain subscription tool (Mode A, Phase 1 of the subscription/listener RFC).  **3.1.1** fixes multi-tool sibling references in `task_sequence` (noetl/ai-meta#87 — a later sub-tool can now read an earlier sibling's output via `{{ <label>.<field> }}`); 3.0.0 was a breaking change to `TaskSequenceTool` (data-binding only); 2.16.0 added `McpTool` (R-3 Phase B-2, noetl/ai-meta#39); 2.15.0 added `NatsTool` (R-3 Phase B-1, noetl/ai-meta#38); 2.11.0 added the `ResultFetchTool` (R-2.3 playbook surface for cross-step / cross-node fetches); 2.10.0 added `arrow_codec::try_encode_tabular_json` (R-2.2 tabular shm encoding).  Both [noetl-worker][crate-worker] and [noetl-executor][crate-executor] pin `^3`.  See [`CHANGELOG.md`](https://github.com/noetl/tools/blob/main/CHANGELOG.md) for the full history.

## Related

- [noetl/cli wiki — executor-crate-architecture](https://github.com/noetl/cli/wiki/executor-crate-architecture) — how the CLI's bridge layer maps the YAML `Tool` enum onto this registry.
- [noetl/worker wiki — noetl-executor-adoption](https://github.com/noetl/worker/wiki/noetl-executor-adoption) — how the worker dispatches through the registry from NATS commands.
- [§ H.4 — data plane (Arrow + object_store)](https://noetl.dev/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint#h4-data-plane)

[cli]: https://github.com/noetl/cli
[worker]: https://github.com/noetl/worker
[crate-tools]: https://crates.io/crates/noetl-tools
[crate-executor]: https://crates.io/crates/noetl-executor
[crate-worker]: https://crates.io/crates/noetl-worker
[crate-cli]: https://crates.io/crates/noetl
[src-rhai]: https://github.com/noetl/tools/blob/main/src/tools/rhai.rs
[src-shell]: https://github.com/noetl/tools/blob/main/src/tools/shell.rs
[src-http]: https://github.com/noetl/tools/blob/main/src/tools/http.rs
[src-duckdb]: https://github.com/noetl/tools/blob/main/src/tools/duckdb.rs
[src-postgres]: https://github.com/noetl/tools/blob/main/src/tools/postgres.rs
[src-snowflake]: https://github.com/noetl/tools/blob/main/src/tools/snowflake.rs
[src-transfer]: https://github.com/noetl/tools/blob/main/src/tools/transfer.rs
[src-agent]: https://github.com/noetl/tools/blob/main/src/tools/agent.rs
[src-python]: https://github.com/noetl/tools/blob/main/src/tools/python.rs
[src-provider]: https://github.com/noetl/tools/blob/main/src/tools/provider.rs
[src-script]: https://github.com/noetl/tools/blob/main/src/tools/script.rs
[src-resfetch]: https://github.com/noetl/tools/blob/main/src/tools/result_fetch.rs
[src-nats]: https://github.com/noetl/tools/blob/main/src/tools/nats.rs
[src-mcp]: https://github.com/noetl/tools/blob/main/src/tools/mcp.rs
[crate-flight]: https://crates.io/crates/noetl-arrow-flight-client
[exec-model]: https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md
[src-reg]: https://github.com/noetl/tools/blob/main/src/registry.rs
[src-ctx]: https://github.com/noetl/tools/blob/main/src/context.rs
[src-auth]: https://github.com/noetl/tools/tree/main/src/auth
[src-tmpl]: https://github.com/noetl/tools/blob/main/src/template.rs
[src-res]: https://github.com/noetl/tools/blob/main/src/result.rs
[src-err]: https://github.com/noetl/tools/blob/main/src/error.rs
[src-arrow]: https://github.com/noetl/tools/tree/main/src/arrow_codec
- [Result Contract Stability](Result-Contract-Stability) — `ToolResult` is `#[non_exhaustive]`; how to add a field (noetl/ai-meta#330)
- [Continuous Integration](continuous-integration) — the PR gate: `--all-targets` + a separate doctest run, clippy gating with no allow-list, and the unpinned toolchain
