# ProviderTool (`kind: provider`)

Executes typed cloud-provider operation specs from a playbook step so that
infrastructure provisioning and day-2 operations run as NoETL playbooks instead
of shelling out to `gcloud` / Terraform. The first backend is Google Cloud over
REST; the `kind: provider` surface keeps AWS / Azure as explicit,
not-yet-implemented arms.

Source:
[`src/tools/provider.rs`](https://github.com/noetl/tools/blob/main/src/tools/provider.rs).
Registered in `create_default_registry`; the worker and the CLI local runtime
(`noetl exec --runtime local`) both dispatch it — same tool, no per-runtime
reimplementation.

## Step shape

```yaml
- step: ensure_project
  tool:
    kind: provider
    provider: google              # google (aws / azure are reserved seams)
    runtime: rest                 # rest (backend) | rust-sdk (deferred → rest)
    action: google.cloudresourcemanager.projects.ensure
    dry_run: "{{ workload.action != 'apply' }}"
    input:
      project_id: shastaratech-youtube-prod
      parent: folders/20-media
    auth:                         # REQUIRED for a real (apply-mode) call
      type: gcp_adc
      credential: gcp_org_admin
      scopes: ["https://www.googleapis.com/auth/cloud-platform"]
    poll:                         # optional — bounds the LRO wait
      max_attempts: 30
      interval_ms: 2000
      max_wait_secs: 120
```

## Action grammar

`google.<service>.<resource>.<verb>`. The short `<resource>.<verb>` form is
also accepted when a `service:` domain is supplied (the shape the
gcp-org-playbooks emit) — e.g. `projects.ensure` +
`service: cloudresourcemanager.googleapis.com`.

| Action | Kind | Apply-mode converge |
| --- | --- | --- |
| `cloudresourcemanager.folders.list` | read | single GET |
| `cloudresourcemanager.folders.ensure` | mutate | list under `parent` → create (LRO) if no ACTIVE folder with `display_name` |
| `cloudresourcemanager.organizations.iam.get_policy` | read | single `getIamPolicy` |
| `cloudresourcemanager.organizations.iam.ensure_binding` | mutate | `getIamPolicy` → add `{role,member}` if absent → `setIamPolicy` |
| `cloudresourcemanager.projects.describe` | read | single GET |
| `cloudresourcemanager.projects.ensure` | mutate | GET → create (LRO) under `parent` on 404 |
| `cloudbilling.projects.link` | mutate | GET `billingInfo` → PUT if the account differs |
| `cloudbilling.billing_accounts.iam.get_policy` | read | single `getIamPolicy` |
| `cloudbilling.billing_accounts.iam.ensure_binding` | mutate | `getIamPolicy` → add binding if absent → `setIamPolicy` |
| `serviceusage.services.list_enabled` | read | single GET |
| `serviceusage.services.enable` | mutate | GET service state → enable (LRO) if not `ENABLED` |

## Plan vs apply

- **`dry_run: true` (default — never silently mutates).** Returns the request
  the tool *would* send (`result.data.would_call`) without touching the network
  or minting a credential. `result.data.converge` names the strategy that apply
  mode would run (`ensure_folder`, `ensure_iam_binding`, …).
- **`dry_run: false` (apply).** Requires an explicit `auth:` alias — there is
  **no ambient-ADC fallback**. Omitting `auth:` on a real call yields a
  `Configuration` error and makes no network request.

## Idempotent GET-first converge

Every mutating action reads actual state first and only writes when the desired
state is absent, so **re-running any ensure is a no-op** (`changed: false`) once
converged. The converge is **stateless** — desired-vs-actual is derived from the
live cloud API, not a local state file — so it holds regardless of the platform's
eventual state/ownership model.

IAM `ensure_binding` reads the whole policy, adds the member to the role binding
(or appends a new binding), and writes the full policy back with the `etag`
preserved for optimistic concurrency — it never clobbers unrelated bindings.

## Long-running Operations (LRO)

Folder/project create return a long-running Operation. The tool polls
`GET {operation.name}` until `done` or the configured bound (`poll.max_attempts`
/ `poll.interval_ms` / `poll.max_wait_secs`, whichever trips first). On timeout
it returns a descriptive `ExecutionFailed` that names the operation and the
resume path — re-running the ensure is safe (the GET-first converge makes the
retry a no-op once the operation completes).

**Overflow (documented, not built):** an operation that legitimately exceeds any
sane inline bound should hand off via the callback/hook pattern — the create
call captures `operation.name` + `execution_id`, returns and frees the worker
slot, and a watcher emits a resume event on completion. This keeps a worker slot
from being held for a multi-minute cloud operation (the execution-model callback
rule). See the module docs for the full shape.

## Secrets

The resolved bearer token lives only on the outbound request — never in the
result, the `would_call` echo, spans, or errors. A field-allowlist redaction
scrubs any sensitive-looking key (`token`, `secret`, `credential`, `api_key`, …)
from echoed input / request bodies as defence in depth.

## Not in scope (by design)

- **No delete/destroy verbs** — destructive actions are gated pending a human
  guardrail decision.
- **No state/ownership/drift layer** — stateless GET-first converge only.
- **`runtime: rust-sdk`** — accepted and mapped to the REST backend; the gRPC
  SDK backend is a later swap behind the same YAML surface.

## Related

- [Tool kinds overview](tool-kinds-overview)
- [noetl/cli wiki — executor crate architecture](https://github.com/noetl/cli/wiki) (the `tools_bridge` arm that dispatches this tool in local mode)
- Umbrella: [noetl/ai-meta#189](https://github.com/noetl/ai-meta/issues/189)
