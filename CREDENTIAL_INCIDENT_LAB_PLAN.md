# Credential Incident Lab — iximiuz Labs design

## Outcome and exercise boundary

An engineer should finish a 35–45 minute session able to: detect a suspicious action in a busy log environment; follow request, audit, and leak evidence across services; distinguish one credential from other keys owned by the same person or service; determine the privilege that made the action possible; revoke an unused key or rotate an in-use key; and prove that the old key fails while legitimate work still succeeds. A two-key case requires containing both, including a leaked key that has not yet been used.

This is a **closed-world simulation**. All users, keys, data, attacker traffic, and external-looking addresses are synthetic and confined to the playground. No cloud account, paid log service, or real secret is required. A new playground instance starts with a fresh identity store, seed, traffic history, and answer key. The learner-facing prompt reports a symptom and the investigation goal, never a key ID, service, stream, or command sequence.

The exercise should reward an evidence chain rather than memorized queries:

`unusual action → request ID → authenticated credential ID → owner and effective scopes → leak event/artifact → containment → failed replay and healthy legitimate use`

## Recommendation

Build a custom `flexbox` playground with the same five-VM resource envelope already tested by Break Team. Run normal application services on two k3s nodes; keep the identity store and a private scenario controller outside the cluster. Use one lightweight central log store so learners can discover streams, then let them verify findings in native logs and the credential admin CLI. Treat “serverless” as an optional short-lived k3s Job in the first release. A real external serverless provider would add account, network, and cost dependencies without improving the credential-triage lesson.

| VM | Budget | Purpose and logs |
| --- | ---: | --- |
| `edge-01` | 1 vCPU, 1 GiB | Nginx gateway, access/error logs, browser terminal and synthetic legitimate clients. |
| `app-01` | 1 vCPU, 2 GiB | k3s control plane and worker; `auth-api`, `orders-api`, `catalog-api`, `billing-api`. |
| `app-02` | 1 vCPU, 1.5 GiB | k3s worker; replicas plus `export-worker` and short-lived diagnostic Jobs. |
| `data-01` | 1 vCPU, 1 GiB | PostgreSQL for tenants, principals, credential metadata, grants, and audit events. |
| `ops-01` | 1 vCPU, 2.5 GiB | Log store, read-only investigation UI, scenario controller, and evaluator; `noSSH: true`. |

Total: **5 vCPU / 8 GiB**. This reuses a measured layout, **not** a measured capacity result for the proposed log stack. Bake pinned images and dependencies into the root filesystems; do no package installation or public image pull during a learner session. Apply k3s manifests once at initial boot, rather than through its auto-deploy directory, so a restart does not undo a learner's repair. Keep the controller's seed, master copy of raw keys, answer map, and evaluator credential solely on `ops-01`; distribute individual key values only to their actual service binding or selected leak artifact. Its HTTP UI may show feedback, but not private state, and controller logs must never enter the learner's log index. `noSSH` is an anti-spoiler boundary for this disposable lab, not a strong security boundary against a participant with root on every reachable VM.

**Log store:** Start with single-node VictoriaLogs and its built-in browser query UI on `ops-01`; agents forward structured JSON from Nginx, journald, k3s containers, and identity audit events. Its UI can browse fields and streams before a learner knows a query. Test it at the planned rate before adopting it; if the benchmark fails, use a single-binary Loki deployment, not an external service. Keep native `journalctl`, `kubectl logs`, and SQL available as alternate paths. Cap steady logging at roughly 5–15 events/second, allow brief bursts, and aim for less than 100 MiB of raw log data in one session. Bound log-store memory and disk use; the exact limits come from a free-tier spike.

## The believable system

Use a small multi-tenant order platform. Customers read a catalog, place orders, and request invoices. Staff can issue credits and export tenant data. The underlying data is fake, but requests change real PostgreSQL rows and produce real service/audit logs. TypeScript for a small frontend, Go for the gateway-facing auth/order APIs, and Python for billing/export workers match the existing Break Team build skills; use a single language if it materially cuts implementation time. Cross-service behavior matters more than language variety.

The auth service owns API keys. Its PostgreSQL table stores only a keyed hash of each secret, plus an opaque `credential_id`, principal, name, creation time, last-use time, state, and scope grants. The service emits append-only audit rows for issuance, grant changes, authentication, privileged action, rotation, and revocation, and forwards a protected copy to `ops-01`. It never stores raw key material in the learner-visible roster. Every request carries a `request_id` through gateway, auth, API, and worker logs; `credential_id`, `principal_id`, `tenant_id`, `service`, `event`, `outcome`, and timestamp have stable names across all variants. A real rotation creates a new secret and credential ID, updates an in-use service binding, and disables the old one. A real deletion/revocation disables a key without changing unrelated keys, while retaining an audit tombstone.

Seed **6–8 human users** and **3–4 service principals**, each with 1–3 active keys: about 16–22 active credentials plus a few expired or previously revoked ones. At least two principals have multiple similarly named keys. Several legitimate privileged keys exist, and one role grant changes during the baseline. Background traffic includes normal admin exports, routine rejected requests, scheduled key rotation, and service errors unrelated to the incident. These are causal distractors: none may require containment, and none may be the only source of an answer.

The anomalous action is a successful privileged operation from a compromised key, such as an unusual tenant export or credit approval. A second affected key may be present in a leaked bundle without ever being used. “Escalated privileges” must be explicit in the evidence: a `grant_changed` event or effective-scope lookup shows why the key can perform the sensitive operation. The grant can predate the leak; avoid inventing a privilege-escalation exploit as part of this lesson.

## Incident templates and variation

Choose from **authored, validated templates**, rather than freely combining fields. The controller chooses a template and parameters using a cryptographically random seed at session start. Store the seed privately for replay and show it only after completion. Each template defines leak mechanism, first symptom, log streams, permissible key types, containment method, distractors, and evidence events. Randomize principal/tenant/key names, attacker timing and source label, normal traffic, and one or two affected credential IDs. Do not randomize the stable event schema or make a required clue disappear.

| Template | First visible anomaly | Leak and cross-stream proof | Expected containment |
| --- | --- | --- | --- |
| **Support export** | Gateway access log shows an export at an unusual time; billing API and auth audit give different pieces of the story. | A temporary diagnostic request capture on `edge-01` recorded an Authorization header. The capture-access event and auth audit link the same key to the export. The key belongs to a support user with two other keys. | Revoke the exposed human key; leave their other keys and legitimate exports working. |
| **Worker bundle** | Export worker reports an unexpected bulk job; gateway logs initially look routine. | A support bundle served from a diagnostic endpoint included one or two service-key values. The access log proves retrieval; the worker and auth logs identify use or exposure. | Rotate each exposed in-use service key and update the service binding; the old values must fail. |
| **Release trace** | Auth audit shows a privileged key used from a new client, while the first business-service log only shows a successful credit. | A short-lived deployment Job wrote a verbose trace containing one or two keys. Its Job log and artifact-access log connect the leak to the subsequent credit; one key may be unused. | Revoke an exposed human key and rotate an exposed service key if both are selected. |

All raw credentials are generated for the instance. Outside the selected leak path, logs record only IDs and safe fingerprints. The selected capture or bundle can contain the synthetic raw value, as a real leak would; do not mirror it into the incident UI, scenario config visible to learners, or public documentation. Include expired keys and unrelated diagnostic records in leak artifacts so “find a token string” is insufficient. Every affected key must have an accessible leak artifact and an effective-privilege record. The controller's attack client calls the actual edge endpoint with the leaked key, then later retries it to test containment; it does not contact any external target. If a simulated public IP is shown, label it as simulated in the debrief.

For the first playable slice, implement **Support export** with randomized identities and timings. Add **Worker bundle**, then **Release trace** and two-key cases only after the first slice passes end-to-end checks. A new stream name alone does not count as a new template; the causal path and first useful evidence must differ.

## Learner flow and feedback

1. **Baseline, ~2 minutes:** The room shows service health, recent activity, a short architecture map, and access to the log UI and terminal. It gives no “suspicious” filter. A preflight verifies log ingestion, healthy business transactions, and credential API readiness.
2. **Incident, ~3–5 minutes:** The controller makes the leak visible in its selected source, then simulates attacker acquisition and one privileged action. A generic alert reports elevated export/credit volume or a policy deviation, never the source stream or key ID. Attack attempts continue at a low rate until the relevant keys are contained.
3. **Investigation:** Learners search across streams and time, follow request IDs, inspect credential metadata and grant history, and record a finding. The room accepts a list of credential IDs plus event IDs for unusual action, leak, and privilege evidence. It checks relationships, not the exact query or command used. It can say which *evidence category* is missing without revealing another key.
4. **Containment:** A normal `keys` admin CLI supports `list`, `show`, `history`, `rotate`, `revoke`, and `delete` (a revocation that retains an audit tombstone). The CLI behaves like an operational tool and does not include a `solve` command. Rotating a service key updates its binding through a documented workflow; revoking it without replacement breaks legitimate traffic and is not a pass. A human key can be revoked or deleted directly. Accept any equivalent API operation that creates the same safe state.
5. **Verification and debrief:** The evaluator tries each old leaked key against an auth and a privileged endpoint, verifies replacement/service traffic, checks the unaffected key cohort, and watches for a stable interval. The room reveals the full evidence chain, seed, unused exposed keys, and outcomes only after completion or explicit “end exercise.”

Hints should progress from method to location: first compare privileged actions against the baseline; next correlate request IDs and credential IDs; finally inspect key history and the diagnostic or Job logs around the earliest odd request. Delay source-specific hints until the final tier. Include a pause or time-limit notice because the free-tier session is ephemeral.

## Evaluation rules that prevent shortcuts

The evaluator is independent of the central log index. It reads its private answer map and the live auth/database state, and makes real requests through `edge-01`. Missing data or an unhealthy dependency is **unknown/fail**, never success. A pass requires all of the following for a sustained window:

- Every exposed credential's **old secret** is rejected; a remaining unused but leaked key fails this check until contained.
- The privileged action attempted with each old secret is denied, and attacker retries cease succeeding.
- A rotated service has a new active key and performs its normal workflow; a revoked human key's other legitimate keys still work.
- Every unaffected credential remains active with its expected scopes, and a sample of their principals and customer journeys still work, so blanket disablement, auth bypass, stopping the attacker process, or shutting down the service cannot pass.
- Submitted evidence IDs link the same affected key(s) to leak, effective privilege, and suspicious use or documented exposure. The final rationale remains a human debrief prompt; do not pretend a string match grades quality of reasoning.

Use two feedback levels: during the incident, report operational facts such as “old key still accepted” or “legitimate export failing,” without disclosing target IDs; after completion, show per-key details. Persist audit events outside the component learners may restart, and test an interrupted rotation, delayed log ingestion, wrong-key revocation, and a deleted service key. Do not require a particular sequence of commands.

## Build and validation plan

1. **Substrate spike:** Clone the Break Team resource layout into a private, unpublished custom manifest; boot with `labctl playground start --as-free-tier-user`. Measure cold start, CPU, RAM, disk, and query latency with the chosen log store and 5–15 events/second. Confirm all five streams remain queryable after pod restarts and that the log UI works through a browser tab. Recheck current session limits from the play spec.
2. **Identity and traffic:** Implement hashed keys, scope grants, audit events, request IDs, rotation/revocation, and normal transactions. Test that two keys from one principal are distinguishable and that legitimate privileged actions appear alongside the malicious one.
3. **One complete incident:** Implement Support export, private controller, real attack replay, evidence submission, and fail-closed evaluator. Conduct a blind run by someone who has not seen the scenario config. Record where they begin, what they query, and whether they can identify the exact key without reading a hidden file.
4. **Variation:** Add the other two templates and one-/two-key modes. Run deterministic seed replay for every template, plus random-seed smoke runs. Assert that each selected clue exists, that at least three log-producing components contribute, and that no single fixed stream/query/credential name solves every case.
5. **Free-tier gate:** Finish a fresh session in under 45 minutes including boot, with enough headroom under the 60-minute measured maximum. Verify memory and disk after a full run, plus the 20-minute idle behavior. Keep an active platform terminal open during browser-only investigation if that behavior remains current.

**Release criteria:** A novice can discover available streams, a practiced engineer can solve each template without a facilitator, a two-key case cannot pass after containing only one, rotating a live service key preserves normal traffic, wrong-key or mass revocation fails, and a fresh free-tier session completes without egress-dependent setup or resource scaling.

## Platform evidence and open engineering checks

- [iximiuz multi-machine playgrounds](https://labs.iximiuz.com/docs/custom-playgrounds/multi-machine-playgrounds) and the [manifest reference](https://labs.iximiuz.com/docs/custom-playgrounds/manifest-reference) document the `flexbox` five-VM limit, the free-tier 5 vCPU/8 GiB total and 2 vCPU/4 GiB per-VM caps, and proportional scaling of oversized requests. The [pricing page](https://labs.iximiuz.com/pricing) lists one concurrent playground and one hour of daily free playtime; [custom-playground guidance](https://labs.iximiuz.com/docs/custom-playgrounds/first-custom-playground) says a free account can hold one custom playground at a time. Check these before publication because platform limits can change.
- [Break Team substrate measurements](/home/adam/projects/breakteam/docs/spike-results.md) tested the proposed five-VM CPU/RAM layout with k3s and PostgreSQL on a free-tier instance. Its 2026-11-04 session API reported 60 minutes maximum playtime and 20 minutes idle; exposed-port traffic and `labctl` did not keep the session active, while an open web terminal did. These are measured behavior, not a published platform guarantee. Its current [manifest](/home/adam/projects/breakteam/playground/manifest.yaml) is a concrete starting point, not a dependency on a running Break Team playground.
- [VictoriaLogs querying](https://docs.victoriametrics.com/victorialogs/querying/) documents the built-in browser UI, and its [FAQ](https://docs.victoriametrics.com/victorialogs/faq/) recommends measuring the actual workload to size CPU, RAM, and disk. Log-store fit in this proposed topology is still unmeasured. The [Loki local setup](https://grafana.com/docs/loki/latest/setup/install/local/) documents a single-binary fallback.
- Validate that diagnostic leak artifacts remain available for investigation after the attacker uses them, while normal services never print key values. Confirm `noSSH` still blocks participant SSH to `ops-01`, and check that the log UI does not expose the private controller via paths or process metadata.

This plan is for a new lab. It does not require modifying or publishing Break Team, and no remote playground needs to be started until the substrate spike is implemented.
