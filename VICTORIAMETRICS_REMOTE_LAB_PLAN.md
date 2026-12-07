# VictoriaMetrics Remote Lab: first release plan

**Decision (2026-12-06).** Build an iximiuz Labs playground that teaches people to investigate metrics in VictoriaMetrics' own vmui. The first release has **Demonstration** and **Guided** modes over the same three lessons. It ends when the learner can support a finding with a query or cardinality view. A later, separate incident project will use those skills to diagnose a genuinely failing system and verify a durable repair.

This is the current first-release scope for the larger [VictoriaMetrics Guide plan](VICTORIAMETRICS_GUIDE_PLAN.md). That earlier plan remains a source for scenario ideas and implementation detail, but its Solo mode, eight-scenario MVP, operator tracks, and scoring are not launch requirements. The split follows the current [Kibana Guide](../kibana-guide/PLAN.md) and [Kibana Quest](../kibana-quest/README.md) relationship: a coached console experience prepares someone for a separate incident lab. [Argo RemoteLab](../argo-remotelab/WRAPPING_UI_PLAN.md) supplies the pattern for teaching where evidence lives in a real product UI.

## What the first release teaches

The learner should be able to open vmui, select a useful time window, find a metric, turn counters into rates, compare a service with its peers and its own baseline, and identify which metric and label account for unusually many series. The coach teaches the *reason* for each action before Demonstration performs it, then gives Guided learners room to do it themselves.

| Lesson | Evidence in vmui | Guided completion | Approximate time |
| --- | --- | --- | ---: |
| **1. Find your way around** | Query page, metric autocomplete or Metrics explorer, graph versus table, and time range | Execute a selected metric over the stated window; answer what its labels and values represent | 5–7 min |
| **2. Which service started failing?** | A request counter, `rate()`, `sum by (job)`, an error-to-total ratio, and the pre-incident baseline | Identify the affected service and start window; cite an executed query whose result separates it from a busy but steady service | 10–12 min |
| **3. What is driving the series count?** | Cardinality explorer's metric and label rankings, then a Query-page check | Identify the metric and ID-like label behind the excess series; distinguish series count from sample rate | 8–10 min |

These are investigation lessons, so there is no application repair, config editor, alert-rule authoring, timed incident, or score in this release. The lessons correspond to `which-service-is-failing` and `series-count-exploded` in the larger Guide plan, with a short orientation mission added ahead of them. Additional Guide lessons can be added later without changing the two-mode contract.

## Learner flow and mode contract

1. The **Lab** tab opens a launcher. The first visit recommends lesson 1 and Demonstration. Each card has its goal, estimated time, and two mode buttons. A short preparation view stays visible until the chosen run has real queryable data.
2. The coach opens vmui on the prepared run. A short brief names the symptom or task without revealing the culprit or the query answer. The page remains the normal VictoriaMetrics UI, with a small movable coach panel.
3. In **Demonstration**, the coach explains the question, visibly uses vmui controls and MetricsQL, pauses on the resulting evidence, and summarizes the conclusion. It can be paused, resumed, advanced, and stopped. It does not mark a lesson complete by silently issuing its reference query on the server.
4. In **Guided**, the learner uses vmui. The panel states the next evidence goal and offers a progressive hint ladder: restate the goal, point to the surface, explain the concept, show a partial query, then **Show me**. A wrong answer points back to the evidence without a penalty. Equivalent valid queries count; the coach never requires one exact string or click path.
5. Both modes end with a concise evidence recap and **Keep exploring** or **Return to lessons**. Exploring keeps the same run available until a visible deadline; starting another lesson replaces it. This is a session-local choice, not a third mode.

Guided progress requires **an action and its result**. Merely opening a page, typing a query without running it, or visiting a cardinality tab cannot pass. For example, lesson 2 accepts a query only when the observed result over the right window shows the affected service's ratio rose while the decoy stayed stable, followed by the learner's short evidence check. Completion is unscored; the debrief reports the finding and any help used.

## Data that makes the lesson believable

Use a small shop-like service fleet with `gateway`, `orders`, `payments`, `catalog`, and `auth`, two or more instances per service, and stable background traffic. A Prometheus-compatible exporter supplies live counters and histograms. `vmagent` scrapes the exporter and remote-writes to a single-node VictoriaMetrics instance; that is a documented VictoriaMetrics collection path. [vmagent documentation](https://docs.victoriametrics.com/vmagent/)

Each run derives its topology choices, affected service, scope, onset, magnitude, and distractors from a scenario key. The same key reproduces the same *relative* incident shape at a new run time; a new key changes enough facts that a memorized service name or query cannot finish the lesson. The generator produces historical samples from the same functions used by the live exporter, imports them before the run becomes ready, then lets scrapes continue. VictoriaMetrics supports JSON-lines historical import at `/api/v1/import`; its documentation calls for resetting the rollup cache after backfill when cached queries may be incomplete. [Import format](https://docs.victoriametrics.com/victoriametrics/#how-to-import-data-in-json-line-format), [backfill cache guidance](https://docs.victoriametrics.com/victoriametrics/#backfilling)

For lesson 2, the busiest service has a larger *absolute* number of errors but a steady error ratio. The affected service has a clear new rise. For lesson 3, one bounded metric family gains an ID-like label with enough distinct values to rank clearly in vmui's cardinality explorer. Keep the excess small enough for the playground's memory budget. The cardinality lesson uses the selected day's actual series and does not depend on a previous-day comparison. VictoriaMetrics documents both the Query page and the cardinality explorer in vmui. [vmui documentation](https://docs.victoriametrics.com/victoriametrics/#vmui)

The materializer records private truth separately from the learner-facing data. Readiness checks run against VictoriaMetrics and require: the decisive signal exists; the baseline and distractor exist; the reference query produces the expected result; a plausible wrong conclusion fails; and live scrape labels match imported labels. The brief, hints, and answer checks come from that same materialized run so they cannot disagree after randomization.

## System design

Start with one Docker-based iximiuz VM and one active run per playground. The normal path is:

```text
iximiuz Lab tab :8080
  → same-origin gateway and launcher
  → native VictoriaMetrics vmui + injected coach
  → observed query/cardinality requests → learning service

controller → one disposable run network
             ├─ single-node VictoriaMetrics
             ├─ vmagent
             └─ fleet exporter
```

| Part | Responsibility |
| --- | --- |
| Gateway | Serves launcher and coach assets, proxies vmui and its read endpoints, records learner query executions and relevant result metadata, and rejects learner access to write/admin API routes. It is the only web port exposed by the playground. |
| Coach | Keeps the brief, hints, visible Demonstration actions, evidence callouts, state after reload, and debrief in the vmui page. Version-specific selectors live in a pinned adapter; the goal graph refers to semantic actions. |
| Learning service | Owns sessions, the shared lesson graph, mode policy, evidence checks, and unscored recap. It accepts server-observed query results plus narrowly scoped browser events such as time-range changes and page visits. |
| Controller | Materializes a seed, starts a clean run stack, imports history, waits for readiness predicates, and reclaims a previous run. Only this private service receives Docker control access. |
| Run stack | Holds the native product and telemetry. It can be destroyed and recreated from the key, leaving no previous learner's series or query history in the next run. |

Port the useful behavior from Kibana Guide and Argo RemoteLab: launcher handoff, visible Demonstration controls, hint ladder, compact coach panel, goal graph, seeded scenario manifest, readiness gates, and browser audit. Reuse contracts where they still fit; implement VictoriaMetrics-specific query observation and vmui targets as a separate adapter. The first release needs only Query, Metrics explorer, and Cardinality explorer targets. It does not need vmalert, Alertmanager, a config editor, or a remediation controller.

The gateway should judge executed requests rather than DOM text alone. It should record expression, time range, step, response status, and a bounded summary of the result, with repeated automatic fetches deduplicated. Validators rerun candidate expressions against the run instance when needed to check meaning. Browser events supply presentation context; the database result supplies evidence. Pin the VictoriaMetrics version used by the adapter and audit it before upgrades.

## iximiuz packaging and operational checks

Use the existing Docker rootfs pattern from Kibana Guide: build first-party images and pinned VictoriaMetrics images ahead of time, put them in a custom rootfs, and run an idempotent boot script. A proposed starting allocation is **2 vCPU, 4 GiB RAM, 12 GiB disk**; measure it on a real playground before treating it as a release requirement. The manifest exposes a Terminal tab for inspection and a Lab `http-port` tab targeted to a new window. iximiuz's manifest reference documents custom machine resources, HTTP tabs, `target: window`, and init tasks. [iximiuz manifest reference](https://labs.iximiuz.com/docs/custom-playgrounds/manifest-reference)

The init task should finish only when the launcher and a baseline run can answer their health probes. A failed start must report a useful error and be safe to retry. Publish images by immutable digest and test a fresh playground from that digest. Keep the lab usable without the terminal; terminal commands are optional inspection aids.

Measure these gates on iximiuz rather than copying estimates from another product:

- Cold boot to usable launcher, mode click to queryable vmui, and peak RAM during backfill and the cardinality lesson.
- Browser behavior through the iximiuz HTTP proxy: coach injection, query observation, navigation, reload, pause and resume, and the `target: window` tab.
- Session lifetime and idle behavior during a lesson and during **Keep exploring**.
- Reset: a new run has only its own series and truth, and a failed or abandoned run is reclaimed.

## Build sequence and release gates

| Stage | Build | Done when |
| --- | --- | --- |
| **0. Platform and vmui spikes** | Pin a VictoriaMetrics release; inspect Query, Metrics explorer, and Cardinality explorer under the same-origin proxy; measure a small import and scrape seam on an iximiuz Docker VM. | The chosen UI targets are automatable, imported and live series agree, and the proposed machine fits or is resized from measured data. |
| **1. One real lesson loop** | Build lesson 2's world, launcher, gateway, controller, learning service, and both modes. | Two different keys produce different valid findings. Demonstration completes visibly; Guided accepts a correct alternate query and rejects a busy-service decoy. Reload and reset work. |
| **2. Complete the launch path** | Add orientation and cardinality lessons, debrief and exploration choice, public wording checks, and browser audit. | All three lessons pass both modes through a fresh iximiuz playground at desktop and narrower viewport sizes. No brief or hint reveals a run-specific answer before its evidence step. |
| **3. Release** | Pin image digests, publish the manifest, and run a fresh learner session. | One person new to vmui can finish Guided lesson 2 from the brief and hints, explain why the busy decoy is wrong, and locate the cardinality culprit in lesson 3. Record observed boot and memory figures. |

Automated checks should focus on the contracts most likely to break: seed determinism, counter continuity at the import/live seam, reference versus wrong-answer queries, hidden-answer wording, API response observation, and visible coach actions. The browser audit should fail if Demonstration skips vmui controls and only advances state internally. The release gate runs on the actual playground, not just local Docker.

## Handoff to the later incident project

The later project should be an independent playground with a running application, synthetic customers, a real fault, a repair surface, and an evaluator that checks customer recovery and collateral effects. One candidate first incident is a bad checkout release: VMUI shows a rising payment error ratio, the learner identifies the affected version and service, repairs the release through Git or an operations tool, and verifies the customer path and metric recovery. The final scenario should be chosen after the Guide's investigation loop works.

VMUI is the evidence console here. Its documented tools query and explore metrics; an application repair needs a suitable operations surface such as Git, Argo CD, or a terminal. If the later incident is a VictoriaMetrics configuration fault, that project can add a controlled config and reload surface. The first lab should therefore avoid suggesting that clicking in vmui itself fixes an application. [vmui capabilities](https://docs.victoriametrics.com/victoriametrics/#vmui)

Reserve only a small connection contract now: stable lesson and skill IDs, links that can open a specific lesson and mode, and a shared vocabulary for `job`, `instance`, `route`, `code`, `version`, and evidence windows. Each playground must launch and reset independently. Cross-project progress transfer, common accounts, shared run stacks, and incident scoring wait until there is an actual incident project to integrate.

## Questions to settle with the first spikes

1. Can the pinned vmui adapter perform and visibly confirm a query and a cardinality selection behind the iximiuz proxy? If a control cannot be driven reliably, use a supported vmui route or adjust that lesson's Demonstration without faking the result.
2. What is the measured boot and reset cost of a disposable run stack? Keep it if it meets the learner flow; consider one prewarmed clean stack only if the measured delay warrants the added lifecycle complexity.
3. How many distinct series make the cardinality lesson obvious without exceeding memory and import budgets? Fix a tested bound in the scenario contract.
4. Does a Lab window alone keep an iximiuz session active for the full lesson and exploration interval? Set the exploration deadline from observed platform behavior.
