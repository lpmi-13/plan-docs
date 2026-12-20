# Automatic anomaly bubbling in structured logs: iximiuz Labs plan

**Status (2026-12-20): proposed.** Build a self-contained iximiuz Labs playground in which a learner watches a new fault surface automatically, sees the fields that distinguish the affected events, and verifies the finding against raw logs. Target the **free-tier resource envelope** first. The account owner has a premium account and can test with `--as-free-tier-user`; a paid-size variant is acceptable if the measured free-tier run misses the gates below.

## What the playground demonstrates

Ten small services emit structured JSON events with changing sets of fields. A seeded checkout release changes the error fraction for one version from about 2% to 3%, while a busy service stays steady and request IDs, tenants, and other high-cardinality fields supply distractors. Without a configured `version` metric or a rule naming the affected version, the UI should surface a card like:

> `checkout`: the fraction of `level=error` events for `version=1.2.4` rose from 2.0% (720/36,000) to 3.0% (360/12,000), a 50% relative increase. The rise is concentrated in this version; other versions are steady.

Those numbers are a **scenario design target**, not a benchmark result. The card links to its two time windows, event cohorts, exact counts, and raw-log query. The learner can choose a different interval or cohort and rerun the comparison. A second scenario introduces a new categorical field and a third removes a service's data, so the UI does more than recognize an error-level convention. The learner ends by explaining the evidence; no application repair is needed in the first release.

This is inspired by Honeycomb's BubbleUp comparison of a selected cohort with the other results. The automatic selection and detection are additional features built for this lab; the plan does not claim to reproduce Honeycomb's internal algorithms. [Honeycomb Query Results reference](https://docs.honeycomb.io/reference/honeycomb-ui/query/query-results)

## What the nearby lab plans contribute

| Local plan or project | Useful precedent | Boundary for this lab |
| --- | --- | --- |
| [Credential Incident Lab plan](CREDENTIAL_INCIDENT_LAB_PLAN.md) and [implemented Incident Lab](/home/adam/projects/incident-lab/README.md) | A five-VM free-tier `flexbox` layout, systemd rootfs packaging, VictoriaLogs forwarding, an HTTP tab, init readiness, and actual low-rate resource observations | Its log rate and analytical workload are much smaller; copy the deployment pattern, not its capacity conclusion or incident content |
| [VictoriaMetrics Remote Lab](VICTORIAMETRICS_REMOTE_LAB_PLAN.md) | Seeded history, a stable busy decoy, a readiness check that executes the real reference query, and a fresh-run browser audit | This lab investigates arbitrary structured events in its own UI; it does not need vmagent, vmui, or predeclared metric names |
| [Kibana Quest](KIBANA_QUEST.md) | An evidence-first learner path, real distractors, and a verifier independent of the learner's click path | This first release stops at a supported finding; the repair workflow is a later exercise |
| [Veilid playground plan](VEILID_VIRTUAL_NETWORK_PLAN.md) | Real `--as-free-tier-user` five-VM measurements and a reminder to record the effective resources of a started play | Its 512 MiB node measurements concern Veilid, not log analytics |
| [Broken Loki challenge plan](BROKEN_LOKI_CHALLENGE_PLAN.md) and [analytics pipeline plan](REALTIME_ANALYTICS_PIPELINE_LAB_PLAN.md) | Reproducible image builds, bounded failure tests, and a small first implementation before a k3s extension | k3s and a broker would spend free-tier resources without teaching the core anomaly comparison |

## Critical statistical distinction

An overall field-frequency comparison is insufficient for the main scenario. If `version=1.2.4` continues to receive the same share of requests while its own error fraction rises, the marginal distribution of `version` barely changes. The detector must compare **conditional event rates** as well as field distributions. It may discover `level`, `error`, and `version` from the event data; none of these names or values is baked into an alert rule.

Three operations have separate outputs:

1. **Detect:** compare a current time window with a historical window for each service. Find changes in volume, field presence, categorical value frequencies, numeric distributions, and frequent field-value *pairs* (for example, `version=1.2.4` with `level=error`).
2. **Select:** for a changed pair `A=a, B=b`, select current-window `B=b` events, then compare them with previous-window `B=b` events and current-window `B!=b` events from the *same service*. This lets `A=a` emerge as an enriched dimension instead of making it true by definition. Record exact time bounds and cohort predicates.
3. **Explain:** rank fields and values by how their distributions differ between those cohorts; exclude `B` and other selection-defining fields from the differentiator ranking. Show missingness, counts, percentages, and examples. Report an association or concentration, never a causal diagnosis.

The lab needs a small fixed **envelope** (`_time`, `service`, `host`, `_msg`, and a lab-only run ID) so events can be scoped and ordered. The remaining JSON fields are arbitrary. “No precomputed metrics based on specific fields” still permits generic, bounded window summaries and query-time counters. It does not mean that an unbounded number of fields and values can be analyzed at zero cost.

## Proposed implementation

```text
10 JSON-producing service units on 3 VMs ─┐
synthetic customer/incident driver ────────┼─> bounded forwarders ─> VictoriaLogs
                                           │                         │
                                           └─> readiness checks       ├─> Go analyzer
                                                                     └─> native log browser
Go analyzer ─> finding store + API ─> same-origin lab UI ─> evidence links into raw logs
```

**Storage and collection.** Reuse the [Incident Lab rootfs and manifest pattern](/home/adam/projects/incident-lab/README.md), the JSON-line [forwarder](/home/adam/projects/incident-lab/lab/log_forwarder.py), and the VictoriaLogs [systemd unit](/home/adam/projects/incident-lab/rootfs/ops/etc/systemd/system/victoria-logs.service) as *references*, then make independent code and images for this playground. Ingest nested JSON directly; VictoriaLogs flattens object keys and supports arbitrary log fields. Set stream fields to low-cardinality `service` and `host`; keep `version`, request IDs, and other changing dimensions as ordinary fields. Check that missing or new fields survive ingestion. The documented `/insert/jsonline` parameters support explicit time, message, and stream fields. [VictoriaLogs ingestion](https://docs.victoriametrics.com/victorialogs/data-ingestion/), [key concepts](https://docs.victoriametrics.com/victorialogs/keyconcepts/)

**Analyzer.** A Go systemd unit polls completed windows, queries only the relevant service and time bounds, and streams JSON rows from `/select/logsql/query` into bounded counters. It holds no raw-history cache. Use `/select/logsql/hits` and `/facets` as cheap discovery paths where useful, but do not rely only on facets: VictoriaLogs omits fields with too many unique values from that endpoint, and rare new values may be missed. Use the raw-row scan for the final counts and any displayed finding. [VictoriaLogs querying API](https://docs.victoriametrics.com/victorialogs/querying/)

**Generic feature treatment.** Flatten maps to stable dotted paths; represent absent fields explicitly; cap nesting depth, field count, value length, and event size. Treat booleans and short categorical strings as categories. Parse numeric strings cautiously and compare quantile bins; keep identifier-like values searchable but exclude near-unique values from pair enumeration by a measured uniqueness rule. Keep a bounded number of candidate values per field plus an `other` bucket. Show when a cap was hit so a quiet UI cannot imply complete coverage. The field name itself is never a reason to declare an anomaly.

**Detector, first version.** Every minute, compare the last completed 10-minute window against a separate 30-minute baseline for each service. Build counts for each eligible field/value and for bounded pairs of values from *different* fields. For a pair `A=a, B=b`, compare `P(B=b | A=a)` in the current and baseline windows and compare the same change among events without `A=a`. Test both pair orientations and prefer the lower-prevalence value as `B` for the explanation when both pass; this does not require knowing that `error` is an outcome in advance. Require minimum denominators and effect size, calculate an uncertainty interval, control the multiple-testing burden across the candidate set, and require persistence across two evaluations. Score volume and field-presence changes separately. Use adjacent windows for the lab; matched time-of-day baselines are later work. Deduplicate overlapping alerts and retain an event-time watermark so late arrivals do not silently rewrite a finding.

The version example has enough samples by construction: a 30-minute baseline with 36,000 target-version events and a 10-minute current window with 12,000 makes a 2% to 3% change detectable even after candidate screening. At 5–15 events/second across *all* services, the same subtle relative change in a short window would be unreliable. The lab must use a realistic but concentrated traffic burst or a longer observation window; it must never claim to detect every 50% increase regardless of volume.

**BubbleUp result.** For a detected pair, compare current `B=b` events with historical `B=b` events and current `B!=b` events from the same service. The former shows whether the affected cohort's makeup changed; the latter shows where current failures concentrate. Rank categorical values by smoothed proportion difference and support; show numeric quantile or histogram shifts and field-presence changes separately. Never rank `B` as a discovery when `B=b` defines the cohort. Collapse duplicate or tightly correlated fields (for example, `deployment` and `version`) in the top cards, but leave every field inspectable. Include a confidence/coverage indicator, sample counts, and the exact selection filter. The output is a materialized *finding*, not a second copy of all logs.

**UI.** Serve one small first-party web app behind Nginx as an iximiuz `http-port` tab. Show a timeline, live finding cards, side-by-side selected/baseline distributions, and raw-event examples. The analyzer API generates safe, scoped LogsQL links into VictoriaLogs' built-in browser at `/select/vmui/`; the browser never receives a storage write/admin endpoint. A terminal tab offers `journalctl`, unit inspection, and an optional learner query, following the [Incident Lab Nginx route](/home/adam/projects/incident-lab/rootfs/ops/etc/nginx/sites-available/incident-room). Grafana, Prometheus, vmanomaly, k3s, Kafka, and a template miner are not needed for the first lesson.

## Free-tier-first topology and budget

The current iximiuz manifest reference allows up to five `flexbox` VMs. Its published free-tier caps are **2 vCPU/4 GiB per VM and 5 vCPU/8 GiB per playground**; oversized requests may be scaled down. These are platform caps, not an assurance that this workload fits. [Manifest reference](https://labs.iximiuz.com/docs/custom-playgrounds/manifest-reference), [multi-machine guidance](https://labs.iximiuz.com/docs/custom-playgrounds/multi-machine-playgrounds)

| VM | vCPU | RAM | Work |
| --- | ---: | ---: | --- |
| `ops-01` | 1 | 4 GiB | VictoriaLogs, Go analyzer, finding store, Nginx/UI; `noSSH` protects private scenario state from casual inspection |
| `app-01` | 1 | 1 GiB | 3 synthetic services and forwarder |
| `app-02` | 1 | 1 GiB | 3 synthetic services and forwarder |
| `app-03` | 1 | 1 GiB | 4 synthetic services and forwarder |
| `load-01` | 1 | 1 GiB | Customer traffic, seeded baseline/incident driver, optional terminal |
| **Total** | **5** | **8 GiB** | Free-tier ceiling |

Use one small Go binary configured by service name for the ten systemd units. This preserves distinct streams and processes without ten language runtimes. Bake the binaries, UI assets, and the pinned VictoriaLogs binary into OCI root filesystems. The existing Incident Lab runs five VMs at the same total **5 vCPU/8 GiB** and capped VictoriaLogs at **900 MiB**, but its measured log rate was only about **5–15 events/second**, with roughly 28 MiB VictoriaLogs RSS in one live sample; that is evidence of packaging and low-rate operation, **not** evidence that this analyzer fits at 1,000 events/second. [Incident Lab ledger](/home/adam/projects/incident-lab/LEDGER.md)

Start `ops-01` with measured limits near 1.5 GiB for VictoriaLogs and 768 MiB for the analyzer, one concurrent analytical query, and room for the OS, Nginx, page cache, and short ingestion bursts. Tune VictoriaLogs cache and query time/range/concurrency limits together; its cache flag is not a whole-process memory limit, and aggregation pipes can consume additional query memory. `MemoryMax` protects the VM but can expose an undersized budget as failures. [VictoriaLogs query limits](https://docs.victoriametrics.com/victorialogs/querying/#resource-usage-limits)

Target **50–100 events/second steady** for the exercise and test a **1,000 events/second peak** as a bounded load experiment. Do not promise sustained 1,000 events/second until ingestion and simultaneous BubbleUp queries pass on a real free-tier run. For planning, `rate × average JSON bytes × duration` gives raw bytes: 1,000/s × 400 B × 1 hour is about **1.44 GB raw**. Compression and index size depend on the fields and values. Give `ops-01` a 12–16 GiB root drive, a short retention period, and a measured disk cap of at least 1–2 GiB for the spike; the Incident Lab's 256 MiB cap is too small to assume for this lesson's history. Measure actual disk usage after backfill and peak traffic. [VictoriaLogs sizing guidance](https://docs.victoriametrics.com/victorialogs/faq/)

If one `ops-01` vCPU misses the query-latency or ingestion-lag gate, use the premium envelope for the same five VMs: **2 vCPU/6 GiB on `ops-01` plus 1 vCPU/1 GiB on each other VM**, or 6 vCPU/10 GiB total. Keep the experiment and learner flow identical. This is a fallback proposal, not a predicted capacity threshold.

## Playground packaging

Create a separate repository and `flexbox` manifest. Model it on the Incident Lab [manifest renderer](/home/adam/projects/incident-lab/playground/render_manifest.py): a private 172.16.0.0/24 network, one pinned OCI rootfs per role (or one image configured by hostname), digest validation, a Lab HTTP tab, a terminal tab, and an init task that waits for *queryable baseline data and a completed detector pass*, not merely an open port. Keep a private scenario seed and truth file on `ops-01`; do not send them to VictoriaLogs. Use systemd dependencies and retries so a restart is safe. Package all dependencies at build time; startup does no external downloads.

The controller should generate a new seed per fresh play, backfill the baseline, start live traffic, then inject the fault only after the readiness probe confirms baseline counts. Use one same-origin route for the UI and the read-only VictoriaLogs browser. A reset creates a fresh scenario state and clears old findings and logs, or directs the learner to start a fresh play if in-place reset proves costly. Pin versions and record the image digest and measured resource profile for each release.

## Build order and acceptance gates

| Stage | Deliverable | Pass condition |
| --- | --- | --- |
| 0. Statistical fixture | Offline generated JSON with baseline, target version, stable busy decoy, high-cardinality IDs, missing fields, and a null case | Conditional pair scan ranks the target version/error pair; the null case stays quiet; reported counts match the raw fixture |
| 1. Single-VM spike | VictoriaLogs + analyzer + UI + 10 logical services on one private free-tier VM | Raw JSON survives ingestion; a seeded finding links back to exact raw rows; memory, CPU, query duration, and disk are recorded |
| 2. Five-VM free-tier play | Systemd units, forwarders, driver, private manifest, readiness task | All ten streams arrive; two different seeds give different culprits; no incident appears before the baseline is queryable |
| 3. Load and failure gates | 50–100/s steady, short 1,000/s peak, concurrent learner drilldown, restarts | No unexplained drops or OOM; detector lag <2 minutes after a completed window; a BubbleUp view opens within 5 seconds at steady load; live raw counts agree with findings |
| 4. Learner and release | Brief, UI, evidence trail, reproducible build, fresh-play audit | An unfamiliar learner finds the affected cohort and explains why the busy decoy is not anomalous; false-positive and no-data cases are clear; all limits and timings are recorded from the target tier |

If a gate fails, first shrink the query horizon or candidate budget and show the resulting coverage limit. If that would hide the intended 2%-to-3% change, run the same manifest in the premium-size variant. Preserve the raw evidence and avoid silently weakening the scenario.

## Open measurements

1. Peak RAM and CPU for VictoriaLogs **while ingesting and serving the analyzer's bounded scan**, not ingestion alone.
2. Candidate count, raw rows scanned, query duration, and detector lag for a two-window pair comparison at each load level.
3. Real event size, compression, disk usage, and backfill time for the seeded 30-minute baseline.
4. Whether `ops-01` can keep the UI responsive with one vCPU while the analyzer runs. A faster query on a paid VM does not establish free-tier fit.
5. Browser routes, session lifetime, and read-only log access through the iximiuz HTTP tab on a fresh play.

The numbers in this plan are budgets and acceptance targets until a live spike records them. In particular, lower ingestion rate alone does not establish a VictoriaLogs memory floor: query shape, field cardinality, backfill, and concurrency still determine the peak.
