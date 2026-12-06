# Kind-Val Runners

Standalone end-to-end validation scripts under
[`scripts/`](https://github.com/noetl/e2e/tree/main/scripts) that
drive a fixture through the live runtime on a local **kind**
cluster and assert on the resulting event log / metrics. They are
the cheap regression gate before a GKE rollout
([deployment-validation](https://github.com/noetl/ops/wiki)).

Each runner is self-contained bash: preflight → register → run →
wait for terminal status → assert. They talk to the NoETL server
over `localhost:8082` (port-forward) and to the cluster over
`kubectl --context kind-noetl`.

There is no `scripts/README`. The CLI examples below are taken
from the runners themselves on `main` (`9cc5dda`, after the
`noetl exec` / `execute` → `noetl run` sweep in
[PR #89](https://github.com/noetl/e2e/pull/89) and
[PR #90](https://github.com/noetl/e2e/pull/90)).

## The original two runners

| Script | Proves |
|---|---|
| [`kind_validate_fanout_reduce.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_fanout_reduce.sh) | The orchestrator's fan-in / reduce **barrier** gates dispatch until both upstream branches finish — exactly one `step.enter` for `reduce_customer`, and its `command.completed` lands after both upstreams. |
| [`kind_validate_container_callback.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_container_callback.sh) | The `noetl-k8s-watcher` observes a Tool::Container Job's terminal state and POSTs the container-callback, bumping the server's `noetl_container_callback_total{state=…}` counter. |

## Other runners on `main`

`scripts/kind_validate_*.sh` has grown past those two. The
inventory below is the full set on current `main`; one-line
descriptions are from each script's header, not a re-derivation
of what the fixture asserts.

### Orchestration, state, and gates

| Script | Proves |
|---|---|
| [`kind_validate_atomic_item_context.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_atomic_item_context.sh) | Atomic-working-item context contract: a downstream step that binds one upstream output receives only that slice when `NOETL_ATOMIC_ITEM_CONTEXT` is on. |
| [`kind_validate_cancel_finalize_gate.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_cancel_finalize_gate.sh) | ExecutionService cancel + finalize under the CQRS write-path chokepoint. |
| [`kind_validate_event_read_path_phase6.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_event_read_path_phase6.sh) | The never-scan invariant under the Phase-6 audit-only event read path. |
| [`kind_validate_orchestrate_offserver.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_orchestrate_offserver.sh) | The orchestrator drive runs off the server, on the system worker pool. |
| [`kind_validate_orchestrate_gate.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_orchestrate_gate.sh) | That off-server drive under the CQRS `PUBLISH_ONLY` gate. |
| [`kind_validate_state_builder_offserver.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_state_builder_offserver.sh) | Off-server state-builder drive cutover under the CQRS `PUBLISH_ONLY` gate. |
| [`kind_validate_replica_coherence.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_replica_coherence.sh) | Multi-replica coherence for the off-server drive's per-execution watermark and descriptor. |
| [`kind_validate_side_effect_barrier.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_side_effect_barrier.sh) | Phase E side-effect durability barrier under the off-server gate (GCS backend). |

### Result tier

| Script | Proves |
|---|---|
| [`kind_validate_result_uri_accept.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_result_uri_accept.sh) | Phase A: canonical-result-URI shadow accept under the off-server gate. |
| [`kind_validate_result_materializer.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_result_materializer.sh) | Phase B: shadow Feather result-tier materializer under the off-server gate. |
| [`kind_validate_result_resolve.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_result_resolve.sh) | Phase C: resolve-by-URN read path (GCS backend). |
| [`kind_validate_result_mint_authoritative.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_result_mint_authoritative.sh) | Phase D: minting flip — URN → Feather/GCS as the authoritative result store. |
| [`kind_validate_result_producer_stage.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_result_producer_stage.sh) | Producer-staged result tier (Option A) under the off-server gate. |
| [`kind_validate_result_tier_gc_dr.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_result_tier_gc_dr.sh) | Phase F: result-tier GC + DR (GCS backend). |

### Subscriptions

| Script | Proves |
|---|---|
| [`kind_validate_subscription_kafka.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_subscription_kafka.sh) | Kafka subscription-backend live E2E. |
| [`kind_validate_subscription_pubsub.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_subscription_pubsub.sh) | Pub/Sub subscription-backend live E2E. |
| [`kind_validate_subscription_runtime.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_subscription_runtime.sh) | Continuous subscription runtime (Mode B) + header-directive engine. |
| [`kind_validate_subscription_push.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_subscription_push.sh) | Gateway push-ingress (Mode C) + auth-gated directive trust. |
| [`kind_validate_subscription_spool.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_subscription_spool.sh) | Store-and-forward spool + per-downstream circuit breaker. |
| [`kind_validate_subscription_spool_s3.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_subscription_spool_s3.sh) | S3 (MinIO) spool backend, plus related spool refinements. |
| [`kind_validate_subscription_cloudrun.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_subscription_cloudrun.sh) | Out-of-cluster Cloud Run subscription runtime. |
| [`kind_validate_subscription_scale.sh`](https://github.com/noetl/e2e/blob/main/scripts/kind_validate_subscription_scale.sh) | Scale-hardening: batch dispatch, opt-in dedup window, per-subscription rate limits. |

## CLI-surface contract

The runners drive the **current** `noetl` CLI command surface,
stable from CLI v2.17.0 through the v4.x line (the
[`repos/cli`](https://github.com/noetl/cli) submodule). Five runners
(`kind_validate_fanout_reduce.sh`,
`kind_validate_container_callback.sh`,
`kind_validate_cancel_finalize_gate.sh`,
`kind_validate_orchestrate_gate.sh`, and
`kind_validate_orchestrate_offserver.sh`) preflight this surface and
**fail fast** with a clear message if the installed binary doesn't
expose it.

| Operation | Verb |
|---|---|
| Register a playbook | `noetl register playbook --file <F>` |
| Execute (distributed) | `noetl run <catalog-path> --runtime distributed --json` |
| Terminal status | `noetl status <ID> --json` |
| Event log | `noetl query "SELECT … FROM noetl.event WHERE execution_id = <ID> ORDER BY event_id" --format json` |

`noetl exec` is a hidden deprecated alias of `noetl run`; use `run`.

Notes that bite:

- **Run by the catalog _path_** (`metadata.path`, e.g.
  `tests/fixtures/fanout_reduce_phase6`), not the bare playbook
  name — distributed runtime resolves the path against the
  catalog.
- There is **no CLI `events` verb** today. Pull the event log over
  the Postgres query API; rows are wrapped under `.result`. Order
  by `event_id` (monotonic, commit-ordered) — `noetl.event` has no
  `timestamp` column; the time field is `event_time`.
- Those same five still preflight `noetl exec --help`, but the
  command they actually invoke is `noetl run`.

The pre-v2.17.0 verbs (`noetl playbook register/execute`,
`noetl execution status/events`) were removed. Runners pinned to
them abort on `error: unrecognized subcommand 'playbook'`.

## Running

```bash
# Port-forward the server first (or have it on :8082 already):
kubectl --context kind-noetl -n noetl port-forward svc/noetl-server-rust 8082:8082 &

./scripts/kind_validate_fanout_reduce.sh
./scripts/kind_validate_container_callback.sh --context kind-noetl
```

Both exit `0` on PASS, non-zero on any failed assertion (dumping
server / worker / watcher logs on the unhappy path). Common knobs
are env vars / flags: `--context`, `--namespace`, `--server-url`,
and the `NOETL_*_DEPLOY` overrides (default server deploy is
`noetl-server-rust`). `--timeout` is accepted by most runners,
including `kind_validate_fanout_reduce.sh`; it is not a flag on
`kind_validate_container_callback.sh`.

## Cross-references

- [Home](Home) — the e2e repo overview.
- [ops wiki](https://github.com/noetl/ops/wiki) — the kind cluster
  + the [development playbook](https://github.com/noetl/ops/blob/main/automation/development/noetl.yaml).
- [noetl wiki](https://github.com/noetl/noetl/wiki) — the runtime
  under test (event taxonomy, DSL semantics).
