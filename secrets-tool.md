# SecretsTool — secret resolution (`secrets`)

`SecretsTool` (tool kind **`secrets`**) resolves a secret **reference** to its
value at step-execution time, so a playbook step names a secret instead of
carrying the value. `secrets` is the **one standard kind name** for secret
resolution — the earlier `secret_manager` alias was dropped (noetl/tools#30);
playbooks and keychain entries use `kind: secrets`. The tool dispatches on a
`provider` field to a backend in the
[`secrets`](https://github.com/noetl/tools/blob/main/src/secrets/mod.rs)
module.

Source: [`src/tools/secrets.rs`](https://github.com/noetl/tools/blob/main/src/tools/secrets.rs)
· providers: [`src/secrets/`](https://github.com/noetl/tools/tree/main/src/secrets)

This is **Phase 3** of the Secrets Wallet
([noetl/ai-meta#61](https://github.com/noetl/ai-meta/issues/61)). Phases 1–2
encrypted secrets at rest in noetl-server (envelope encryption + GCP Cloud KMS
for the KEK); Phase 3 resolves secret references against external secret
managers at the worker.

| Provider | Added | Backend |
| :-- | :-- | :-- |
| `env` | (original) | process environment variable |
| `gcp` | **2.19.0** (noetl/tools#30) | Google Secret Manager via Workload Identity |
| `aws` / `azure` / `vault` / `k8s` | planned | AWS Secrets Manager / Azure Key Vault / HashiCorp Vault / Kubernetes Secrets |

---

## Playbook config shape

```yaml
tool:
  kind: secrets          # the one standard secret tool kind
  name: "duffel-token"   # secret id, OR a fully-qualified resource path
  provider: gcp          # env (default) | gcp
  project: my-gcp-proj   # gcp: project id (falls back to GOOGLE_CLOUD_PROJECT)
  version: latest        # gcp: version / stage (default: latest)
```

Result envelope:

```json
{ "name": "duffel-token", "provider": "gcp", "value": "<secret>", "version": "3" }
```

`version` is echoed only when the backend reports the resolved concrete
version (GCP returns the numeric version behind the `latest` alias).

---

## `env` provider

Reads `name` from the worker process environment. Intended for local / dev
runs where the secret is injected into the pod env. Returns
`ExecutionFailed` if the variable is unset.

```yaml
tool: { kind: secrets, name: MY_TOKEN }   # provider defaults to env
```

## `gcp` provider — Google Secret Manager

Resolves against Secret Manager's REST `:access` endpoint. Authentication is
an **ambient GKE Workload-Identity token** minted by the instance metadata
server — the same token source noetl-server's GCP Cloud KMS `KeyManager` uses
for the KEK. No service-account key material is read from the environment, so
nothing secret lands in a worker env var
([`execution-model.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md)'s
secrets rule).

`name` accepts either a short id (`duffel-token` — combined with `project` +
`version`) or a fully-qualified resource path
(`projects/p/secrets/s` or `projects/p/secrets/s/versions/3`), in which case
the path is honored verbatim and `project` is ignored.

Project resolution order: `config.project` → `GOOGLE_CLOUD_PROJECT` →
`GCP_PROJECT`. Absent all three, the tool returns a `Configuration` error.

### Environment knobs

| Var | Default | Purpose |
| :-- | :-- | :-- |
| `GOOGLE_CLOUD_PROJECT` / `GCP_PROJECT` | — | default project when `config.project` is omitted |
| `NOETL_GCP_SM_ENDPOINT` | `https://secretmanager.googleapis.com/v1` | Secret Manager base URL (override for tests) |
| `NOETL_GCP_METADATA_TOKEN_URL` | metadata-server default token URL | Workload-Identity token endpoint (override for tests) |

The token is cached in-process until ~60s before its reported expiry.

### Deployment note

The GKE service account the worker pool runs under needs
`roles/secretmanager.secretAccessor` on the target secrets. The live fetch is
validated on GKE (Workload Identity is not available on the local kind
cluster); request shaping + response parsing are covered by unit tests in
`src/secrets/gcp.rs`.

---

## Related

- [Home](Home) — tool registry overview.
- [noetl/worker wiki — noetl-executor-adoption](https://github.com/noetl/worker/wiki/noetl-executor-adoption) — how the worker dispatches this tool from NATS commands.
- [noetl/server wiki — deployment-specification](https://github.com/noetl/server/wiki) — the encryption-at-rest half (envelope encryption + KMS) of the Secrets Wallet.
- [Umbrella: Secrets Wallet](https://github.com/noetl/ai-meta/wiki/Umbrella-Secrets-Wallet) — the full design across server + tools + worker.
