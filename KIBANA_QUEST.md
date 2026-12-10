# Kibana Quest and the Kibana Guide path to it (discussion draft)

## The experience to build

A learner meets Kibana in [Kibana Guide](../kibana-guide/README.md). The guide shows each technique (demonstration), then walks the learner through it with a coach (guided). When they are ready, a link takes them to **Kibana Quest**, a separate iximiuz Labs playground. There a small shop is already in trouble.

- **The page.** They get a page that says roughly what customers are seeing, and a 30-minute clock starts.
- **The evidence.** Everything they need to decide on the fix is in Kibana.
- **The fix.** It happens outside Kibana: a git revert, a configuration change, a database command or a Kubernetes operation, following a short runbook.
- **The verdict.** An evaluator the learner can't reach decides whether the shop has recovered. Nothing judges how they got there.

This plan covers both projects, because they are built at the same time. Kibana Guide loses its solo mode and shows the hidden packs that teach the Kibana surfaces the quest relies on. Kibana Quest is a new project. The two are joined by a **shared contract**: field names, Kibana version, alert and dashboard conventions, copy rules and links. Each project has its own **ledger**, so separate agents can work on them in parallel.

This is a discussion draft, not an implementation specification. Items under **Decisions so far** are settled. Anything marked **Proposed** is the current direction and remains open.

## Decisions so far

Agreed on 2026-12-01.

**Both projects**

- **One plan, two ledgers.** The plan spans both projects, with one ledger each, so separate agents can work in parallel.
- **No metrics for now.** Infrastructure incidents are too easy to shortcut from a terminal, because `kubectl describe` shows an OOM kill and the image behind it. Learners are also more likely to read metrics in Grafana or Prometheus than in Kibana.
- **No links between the two projects yet.** Decided by the user on 2026-12-09. Kibana Quest isn't ready for learners, so neither project links to the other until the user says it is. In Kibana Guide, the published lab writes an empty `KIBANA_QUEST_URL`, which hides the launcher card and the debrief's quest section (G-5, G-15). Kibana Quest adds no link to the guide. The quest's reveal may still name guide scenarios by title, as plain text. Until the user says the quest is ready, this overrides the score-based quest link below and the guide's release gate.

**Kibana Quest**

- **A standalone project.** It lives in its own directory (proposed name `kibana-quest/`) and is published as its own iximiuz Labs playground. It is not part of Break Team. Code from Break Team and Kibana Guide is copied in where useful. Nothing depends on either project at build or run time.
- **It replaces Kibana Guide's solo mode.** Nothing passes between the two playgrounds except a link.
- **One player.** No team room, spectators or roles.
- **30 minutes to remediate.** The only outcome that matters is whether the system recovered in time. The path is never judged: not the time range, the queries or the order of steps.
- **No hints.** The page says there is a problem and roughly what it is. Nothing else is offered during the incident.
- **Kibana is the fast path, not the only path.** The information needed to fix the incident quickly is only practical to get from Kibana. Getting it with kubectl, psql or log files may still be possible, but it is manual and slow, and that tradeoff is acceptable. Nothing is locked down just to force Kibana.
- **General platform knowledge only.** Fixes use git, kubectl, psql and configuration files. No incident needs knowledge of a programming language. Multi-step work outside Kibana Guide's scope (git operations, k3s operations, database operations) is welcome, as long as the decisive information comes from Kibana.
- **Runbooks are short markdown files,** opened from the lab's IDE tab.
- **No credentials in the catalog.** No incident asks the learner to rotate or change a secret, and no secret is stored in git. This avoids teaching secrets in version control and avoids tools such as sops.

**Kibana Guide**

- **Solo mode is removed.** The guide links to the quest instead.
- **The rule for including a scenario.** A scenario is included when its demonstration and guided modes show specific Kibana UI functionality that no other included scenario shows. Whether two scenarios could be solved by the same method doesn't matter. What matters is whether walking through one shows the learner a part of Kibana the others don't.
- **The seven current scenarios stay as they are.** Removing solo mode is the only change to them. Their scenario files, playbooks, rubrics and briefings stay as they are, and the inclusion rule isn't reapplied to them. The quest link (G-5) is added to the shared launcher and debrief, not to any scenario's files. One exception was agreed on 2026-12-02: their incident timing, where a briefing reports the problem before its first failure (G-10).
- **Six scenarios are added.** Six hidden packs that teach the surfaces the quest relies on are exposed, chosen by the rule above: `active-alert-triage`, `dashboard-drilldown-to-evidence`, `dashboard-panel-inspection`, `esql-top-failing-routes`, `slow-dependency-trace` and `trace-log-correlation`. A learner arriving from the guide has then used those parts of Kibana.
- **The MVP is the thirteen.** Decided on 2026-12-01: Kibana Guide's MVP is now the seven current scenarios plus the six added ones, in demonstration and guided modes. Kibana Guide's README, PLAN.md and FULL_SCENARIO_PLAN.md say so. In the catalog, `"track": "mvp"` marks the scenarios the launcher lists, so each of the six gets it when it meets the exposure checklist.
- **The bulk of the work.** In Kibana Guide, the main work is adding these six. Each is mirrored by quest incidents that need its UI (see "How the quest mirrors the six").
- **Every other hidden pack stays exactly as it is.** That covers its scenario files, playbooks, rubrics, challenge mode and tests. Only the packs exposed for the quest change. Relaxed by the user on 2026-12-02 for shared code: the coach and service code those packs rely on may change, as long as the lab stays fully playable.
- **The open questions, settled on 2026-12-02.** The user left them to the Kibana Guide agent's suggestions:
  - The rebuilt `dashboard-panel-inspection` (G-3) stays as built. Superseded on 2026-12-04: the user found its Inspect finding visible on the dashboard before Inspect, and chose to rebuild it as "the quiet panel" (see the contract change log and G-14).
  - The contract change of 2026-12-02 to the field names table is approved, and applied.
  - `active-alert-triage` gets routine alerts, so its first step is a real choice (G-9).
  - The visible packs whose briefing reports the problem before their first failure get their incident timing fixed (G-10).
  - Of the reworks in Part 2, only `esql-before-after-deploy` goes ahead (G-8). The other three wait until a quest incident needs their UI.
- **One gremlin session, at the end of the plan.** Decided by the user on 2026-12-02. Gremlin rounds take a long time, so they no longer run after each ledger row. Until then each row is verified by unit tests, the coach audit, the live fault matrix, replays of episodes that already failed, and scripted checks. One extensive gremlin session (G-13) runs once the other rows are done, and what it finds is fixed there.
- **Renamed Kibana Guide.** On 2026-12-07 the user renamed ELK-Guide to Kibana Guide (`b7f72a6`): the repository `lpmi-13/kibana-guide`, the directory `/home/adam/projects/kibana-guide`, a new playground `kibana-guide-4b932cb4`, and the rootfs `ghcr.io/lpmi-13/kibana-guide-rootfs`, starting again at `v1`. Ledger rows written before then keep the names they published under: the `elk-guide-83d77dbc` playground and `ghcr.io/lpmi-13/elk-guide-rootfs` `v1` to `v19`. Commit ids are unchanged.
- **The quest link recommends by score.** Decided by the user on 2026-12-07. Every guided debrief ends with the quest link, whatever the score. Above 80% it recommends going on to Kibana Quest. At 80% or less it suggests another guided run first, and the link stays. Linking a guide scenario to one quest incident isn't required (G-15). Held back on 2026-12-09: no debrief shows the link until the user says the quest is ready (see "No links between the two projects yet").

## How to work on this plan

- **Two agents.** One works on Kibana Guide in `/home/adam/projects/kibana-guide`. The other works on Kibana Quest in `/home/adam/projects/kibana-quest`.
- **Stay in your own project.** Each agent changes only its own project and its own ledger. The quest agent copies from Break Team and Kibana Guide but never edits them.
- **The shared contract.** Read it before starting. Neither agent changes a contract item on its own. Propose a change in the contract change log, and it takes effect when the user approves it.
- **Done means tested.** A row reaches **Done** only when it is implemented and exercised by tests or a real playground. Record the evidence (commit, test or playground run) in the row.
- **One shared file.** Both agents edit this file. Change only your own ledger rows, keep edits small, and re-read the file just before writing.
- **Only releases wait.** Development never waits on the other project. Releases do, through the gates in the contract.

Ledger statuses:

| Status | Meaning |
| --- | --- |
| Planned | Not started |
| In progress | Being worked on |
| Partial | Some acceptance checks are still missing, listed in the row |
| Done | Implemented and exercised by tests or a real playground |
| Blocked | Waiting on something named in the row |
| Deferred | Not in the current scope |

## Shared contract

### Kibana version

Both projects run Kibana and Elasticsearch 9.5.2. An upgrade happens in both projects together.

### Field names

The quest's data uses the field names the guide's packs already teach. A quest incident's decisive value must be findable through these fields or through message text.

| Field | Meaning | Visible or exposed guide packs that use it |
| --- | --- | --- |
| `service.name` | The service | `http-error-regression`, `deployment-version-regression`, `rare-error-signature`, `log-pattern-noise-reduction`, `dashboard-drilldown-to-evidence`, `active-alert-triage`, `esql-before-after-deploy` |
| `service.version` | The release a service runs | `deployment-version-regression`, `schema-drift-data-quality`, `esql-before-after-deploy` |
| `service.node.name`, `host.name` | The instance and the host | `deployment-version-regression`, `schema-drift-data-quality` |
| `url.path` | The request path | `discover-time-window`, `http-error-regression`, `deployment-version-regression`, `dashboard-drilldown-to-evidence`, `esql-top-failing-routes`, `active-alert-triage` |
| `http.request.method` | The request method | `http-error-regression` |
| `http.response.status_code` | The response status | `discover-time-window`, `http-error-regression`, `auth-rejection-surge`, `deployment-version-regression`, `dashboard-panel-inspection` |
| `event.outcome` | `success` or `failure` | `http-error-regression`, `auth-rejection-surge`, `deployment-version-regression`, `rare-error-signature`, `log-pattern-noise-reduction`, `esql-top-failing-routes`, `active-alert-triage`, `esql-before-after-deploy` |
| `error.type` | The kind of error | `http-error-regression`, `rare-error-signature`, `dashboard-drilldown-to-evidence` |
| `client.application.name` | The calling client | `auth-rejection-surge` |
| `trace.id` | Joins one request across services | `rare-error-signature`, and the APM packs |
| `event.duration` | Duration in nanoseconds | None yet. The APM packs show durations in their own UI |
| `log.level` | Log level | `log-pattern-noise-reduction` |
| `message` | The log line | All packs |

The quest may add fields of its own, such as Postgres process ids and application names. An incident that depends on one must also be findable from message text, because the guide doesn't teach those fields.

### Alerts

Alerts are Elasticsearch query rules (`.es-query`, consumer `stackAlerts`), the kind the guide's controller creates for `active-alert-triage`. Rule names describe the customer symptom, never the cause.

### Dashboards

Panels are Lens only, because legacy aggregation charts throw errors in 9.5.2. Both projects generate saved objects from code: the guide's `scripts/generate-saved-objects.py`, which the quest copies. The quest's overview dashboard follows the layout of the guide's `incident-overview` dashboard.

### Copy

Both projects follow Kibana Guide's plain-language rules:

- The avoid list in `learning/plain-language.json` and its lint.
- Kibana's own vocabulary is kept, and each term is introduced in plain words where it first appears.
- Incident times are given as a clock time plus "N minutes ago".
- No semicolons.

### Links

- **The quest's playground page:** https://labs.iximiuz.com/playgrounds/kibana-quest-6f3e22af (published by Q-13 with five `v1` image tags pinned to tested digests on 2026-12-02). Kibana Guide doesn't link to it until the user says the quest is ready (decided 2026-12-09).
- **The guide's playground page:** https://labs.iximiuz.com/playgrounds/kibana-guide-4b932cb4 (manifest name `kibana-guide-4b932cb4`, from 2026-12-07, rootfs `ghcr.io/lpmi-13/kibana-guide-rootfs:v1`). It replaces `elk-guide-83d77dbc`, the playground of the project's old name.
- **Scenario titles:** the quest's reveal names guide scenarios by their launcher titles, as listed in the teaching map. If the guide agent changes one of these titles, it records the change in the contract change log.

### Teaching map

| Quest incident | Guide scenarios, by launcher title |
| --- | --- |
| Every incident (the way in) | "Triage an alert you're not familiar with", "Drill down from a dashboard spike" |
| A bad release with a decoy | "Failures after a change", "Server errors after a release", "Rank failing routes with ES\|QL", "Compare before and after a release" |
| One client overloading orders | "An increase in rejected sign-ins", "Server errors after a release", "Rank failing routes with ES\|QL", "Inspect a panel that looks normal" |
| A forgotten session holding a lock | "A rare error in a busy service", "Find the log pattern that matters", "Find the incident window" |
| Slice 2: slow query after an index went missing | "Find the log pattern that matters", "Find a slow dependency in a trace" |
| Slice 2: retries multiplying calls | "Find a slow dependency in a trace" |
| Slice 2: an error that starts deep in the call chain | "Find a slow dependency in a trace", "Correlate a trace with its logs" |
| Later: a scheduled job running too often | "Find the incident window", "Drill down from a dashboard spike" |
| Later: one route sent to the wrong upstream | "Rank failing routes with ES\|QL" |

### Release gates

- **Quest incidents.** An incident is included in a published quest version only when every guide scenario in its teaching map row, plus the "way in" row, is visible in a published guide version.
- **The guide's quest link.** It goes live only when a quest version with at least one incident is published, and the user has said the quest is ready for learners (added 2026-12-09). The first condition is met (Q-13). The second isn't yet.

### Contract change log

| Date | Change | Proposed by | Approved |
| --- | --- | --- | --- |
| 2026-12-01 | Initial contract | Plan | Yes |
| 2026-12-01 | Teaching map narrowed to the packs chosen by the inclusion rule (see Part 2) | Plan | Yes |
| 2026-12-02 | Field names table, last column: add `active-alert-triage` to `service.name`, `event.outcome` and `url.path`, and the rebuilt `dashboard-panel-inspection` to `http.response.status_code`. No field is added or renamed | Kibana Guide agent (G-2, G-3) | Yes, 2026-12-02 |
| 2026-12-02 | Teaching map, row "A bad release with a decoy": add "Compare before and after a release" (`esql-before-after-deploy`, reworked in G-8). Its chart of each release's failure rate per minute shows a bad release's failures starting with its rollout. Field names table, last column: add `esql-before-after-deploy` to `service.name`, `service.version` and `event.outcome`, and drop the note that a reworked pack would use `event.duration` (it charts failures, not durations). No field is added or renamed. Note: under the release gates, the bad-release incident (Q-10) would then wait for a published guide version with G-8 (G-11) | Kibana Guide agent (G-8) | Yes, 2026-12-02, and applied |
| 2026-12-04 | `dashboard-panel-inspection` rebuilt as "the quiet panel" (launcher title "Inspect a panel that looks normal"). The Service health overview's "Failed requests" now counts only status codes from 500 up, and no title or description says so. Customers get a drawn 4xx, which shows in "Requests by status code" (all codes). The old pair ("Failed requests" 400+ beside "5xx events over time", plus "Failed requests by status code") showed the answer before Inspect. The teaching map row ("Set the time, click a series, open Inspect on the panel and read its request") and the field names are unchanged. The quest's own trap ("All error answers", 4xx and 5xx together, said in its description) is the same lesson the other way round: read what a panel counts | User, with the Kibana Guide agent | Yes, 2026-12-04 |
| 2026-12-07 | Teaching map and "How the quest mirrors the six": launcher titles brought up to date. "Triage an alert you don't know" became "Triage an alert you're not familiar with" in G-14 (the user's review of 2026-12-04, item 2), which wasn't logged then. "Inspect two panels that disagree" became "Inspect a panel that looks normal" with the rebuild logged on 2026-12-04, but the teaching map kept the old title. The quest's results page still names both old titles (Q-17). No field, alert or dashboard changes | Plan, at the user's request | Yes: both titles come from the user's review of 2026-12-04 (G-14) |
| 2026-12-07 | ELK-Guide renamed Kibana Guide (see Decisions). The Links line now records the new playground, `kibana-guide-4b932cb4`. No field, title, alert or dashboard changes. The quest names guide scenarios by title only, so nothing in the quest's published version breaks | User | Yes, 2026-12-07 |
| 2026-12-09 | No links between the projects until the user says Kibana Quest is ready. The guide's quest link gains a second release gate, the user's word that the quest is ready, and the Links line notes that the guide doesn't link to the quest's page yet. Kibana Guide's published lab writes an empty `KIBANA_QUEST_URL` (G-5). No field, title, alert or dashboard changes | User | Yes, 2026-12-09 |

## Part 1: Kibana Quest

### Where the pieces come from

| Source | What it is | What the quest copies from it |
| --- | --- | --- |
| [Kibana Guide](../kibana-guide/README.md) | Kibana 9.5.2 lessons with a coach | What each Kibana surface needs from the data (verified live), the Lens saved-object generator, alert rule provisioning, decoy designs, parameter pools, and the plain-language rules with their lint |
| [Break Team](../breakteam/README.md) and [its plan](BREAK_TEAM_PLAN.md) | A team incident lab on k3s across five VMs, monitored with Grafana | The shop services, synthetic customers, k3s on VMs, the evaluator that treats missing evidence as failure, the publish script with pinned digests, the real-VM test harness, and the platform findings in its [spike results](../breakteam/docs/spike-results.md) |

How the quest differs from Break Team:

- Elasticsearch and Kibana take the place of Prometheus and Grafana. Grafana would give the learner a second place to diagnose.
- One player, so there is no room, team inbox, presence, spectator feed or shared login.
- The incident is already running when the learner arrives. There is no **Start shift** wait.
- A catalog of randomized incidents from the start, not one fault.
- A fixed time limit.

### Design rules

#### 1. Kibana tells you which, a runbook tells you how

Each incident has one decisive value: which service, which commit, which client, which database session, which setting. That value comes from Kibana. The runbooks describe each kind of repair with placeholders. All runbooks are present in every run, so they don't reveal which incident is running. Someone who knows git, kubectl and psql at a general level can apply any of them.

#### 2. Fast in Kibana, slow everywhere else

Nothing is locked down. Instead the evidence has a shape that takes a minute in Kibana and much longer in a terminal:

- **Spread out.** The pattern covers many pods, both nodes and several services, so no single `kubectl logs` shows it.
- **Compared with a baseline.** A seeded history of normal operation exists only in Elasticsearch. Only Kibana can tell a new error from one that happens every day.
- **Joined across systems.** An edge request, a pod's log line and a database log line share a trace id or a session id.
- **Numerical.** Rates, percentiles and before/after comparisons need aggregation.
- **Close in time to a cause.** The commit, job run or database session that started the incident appears just before the first failure (surrounding documents).

**Proposed:** the load balancer and the database behave like a cloud load balancer and a managed database. The learner configures the load balancer through the repo and reaches the database with psql. The logs of both arrive in Kibana but not in a shell. Many teams work this way, and it removes `awk` over a local access log as the obvious shortcut.

#### 3. Judge the final state, including side effects

The evaluator never sees what the learner did. It answers Break Team's three questions: did the customer journeys recover, did the recovery hold, and is the system in an acceptable state? Acceptable state includes checks for side effects. These stop a learner from simply trying every possible fix:

- Healthy services stay on their current versions.
- The other routine commits still take effect.
- Only the abusive client is blocked, not a large legitimate one.
- Only the blocking database session ends. The backup session survives.
- Synthetic customers still run, and nothing returns canned success.

Each incident lists its own checks. Each also has at least one plausible wrong fix that the evaluator must reject, tested on real VMs, as Break Team requires.

#### 4. The page names the symptom, never the cause

For example: "Checkout requests are failing more than usual since 14:02 (6 minutes ago): 2.7% against a 1% target." It names the customer journey and the time, and no service, host or field beyond what a customer-facing alert would know.

#### 5. Randomize the decision, not whether it can be solved

Each incident draws its decisive value and its decoys from pools. A fresh playground starts with no record of earlier runs, so the pools need to be large enough that repeats are rare. The page only goes out after real customer impact is confirmed. If injection fails, the incident page says so and offers a fresh start. A learner is never given an unverified incident.

### The system

**Proposed** layout. FlexBox allows at most five VMs.

| VM | Runs | Learner access |
| --- | --- | --- |
| `desk-01` | The learner's workstation: kubeconfig, a clone of the platform repo, psql, the runbooks, and code-server for the IDE tab | Terminal and IDE tabs |
| `app-01` | k3s server and worker | SSH from `desk-01` |
| `app-02` | k3s worker | SSH from `desk-01` |
| `data-01` | PostgreSQL 18, run like a managed database | `noSSH`. psql from `desk-01` with an operations role that can end other sessions (`pg_signal_backend`) and create indexes on the shop's tables |
| `ops-01` | Elasticsearch, Kibana, the edge load balancer, synthetic customers, the git server, the reconciler, the controller, the evaluator and the incident page | `noSSH`. Kibana and incident page tabs |

`ops-01` is heavy. A first sizing for the paid limits of 10 vCPU and 16 GiB per playground (at most 4 vCPU and 10 GiB per VM):

| VM | vCPU | Memory |
| --- | --- | --- |
| `ops-01` | 4 | 7 GiB |
| `app-01` | 2 | 3 GiB |
| `app-02` | 2 | 2.5 GiB |
| `desk-01` | 1 | 1.5 GiB |
| `data-01` | 1 | 1.5 GiB |
| **Total** | 10 | 15.5 GiB |

All of this is to be measured.

| Tab | Kind | Opens |
| --- | --- | --- |
| Incident | `http-port` | The incident page on `ops-01`: the page, the clock, the status, give up, and the reveal at the end |
| Kibana | `http-port` | Kibana on `ops-01` |
| Terminal | `terminal` | `desk-01` |
| IDE | `ide` | `desk-01`, opened on the home folder that holds `runbooks/` and `platform/` |

#### The shop

Copied from Break Team: `storefront` (TypeScript), `catalog` (Python), `orders` (Go) and the `fulfilment` worker (Python), with real traffic from synthetic customers. Slice 2 adds an outside dependency, such as a payment provider stub on `ops-01` with two regional endpoints.

The images are baked into the VMs as in Break Team. Some versions carry deliberate defects that the controller can roll out. The learner never needs to read source code.

#### The platform repo

A git server on `ops-01` holds the shop's desired state, and `desk-01` has a clone:

```text
platform/
  apps/<service>/deployment.yaml   image tag, settings, replicas, resources
  apps/<service>/cronjobs.yaml     scheduled jobs
  edge/routes.conf                 upstream for each route
  edge/blocked-clients.txt         one client name per line
```

**Proposed:** a reconciler on `ops-01` applies the repo:

- **What and when.** It applies `apps/` to the cluster and `edge/` to the load balancer within about 10 seconds of a push, and every 30 seconds after that.
- **Logging.** It logs each apply with the commit id, and that log line reaches Kibana as evidence.
- **Manual changes don't last.** Changes made with kubectl to objects the repo manages are put back, and the runbooks' README says so.
- **Runtime operations stay direct.** Draining a node, ending a database session and creating an index happen directly, not through the repo.

Secrets are created once at boot through the Kubernetes API, outside the reconciler's scope. Nothing in the repo is secret.

**Proposed:** bot "teammates" commit routine changes throughout the session: a replica count, a new route, a log level, a resource adjustment, a version bump for a healthy service. So `git log` always shows a dozen plausible suspects.

#### Telemetry

- **Logs (slice 1).** A log shipper runs as a DaemonSet in k3s and on each VM, covering container logs, journald, the load balancer and Postgres. Elasticsearch ingest pipelines parse the logs, and fields follow the contract.
  - There is no Logstash, which would be a second JVM.
  - Filebeat gives ECS fields and Kubernetes metadata without extra work, and Fluent Bit is lighter. Measure both.
- **Traces (slice 2).** OpenTelemetry SDKs in the shop's services, sent through the Elastic OpenTelemetry (EDOT) Collector or APM Server, so the APM UI shows services, waterfalls and errors. Whether OpenTelemetry-native data fills every APM view in 9.5.2 is untested.
- **No metrics** (decision above).
- **The lab's own machinery never ships to Elasticsearch.** The controller, the evaluator and the answer key log locally on `ops-01` only.
- **Kibana opens without a login,** as in Kibana Guide, where security is off on a single node. The learner can use anything in Kibana, including Dev Tools. That is fine: it is still the data platform.

#### Kibana content

**Proposed:**

- **Data views** for logs, and later for traces.
- **A "Shop overview" dashboard** built with Lens, showing requests, errors and latency by service and path. It shows the symptom, never the cause directly. Its headline error panel counts 4xx and 5xx responses together. That is a realistic trap taken from "Inspect a panel that looks normal": trusting the panel without checking how it counts can mislead.
- **Alert rules:** the customer-facing SLO rule that becomes the page, plus routine rules that fire and recover now and then.
- **No saved searches** that point at an answer.

#### What the lab records

**Proposed:** the evaluator's verdicts and timings only. The quest has no coach and no observer, and it records nothing about what the learner does in Kibana or the terminal.

### The incident loop

1. **Boot.** The VMs start, k3s and the shop come up, and Elasticsearch and Kibana start. A seeder writes about two hours of healthy history shaped like the live data, including the everyday background errors.
2. **Live baseline.** Real traffic runs for a few minutes, so live data continues the history without a gap.
3. **Choose and inject.** The controller picks an incident and its values, records the seed privately, and applies the fault through one of the delivery paths below.
4. **Confirm.** The evaluator confirms real customer impact. Anything unclear counts as not confirmed. If confirmation fails, the incident page says so and offers a fresh start.
5. **Page.** The incident page shows the page and the clock starts. The matching Kibana alert is firing. Before this the incident page shows "Preparing your shift" and warms Kibana's bundle cache, as Kibana Guide's launcher does.
6. **Work.** The learner investigates and repairs.
7. **Clock.** The clock stops when the evaluator first sees recovery. If recovery holds through the stability window, the incident is resolved at that moment. If it fails during the window, the clock resumes. This way the stability window doesn't use up the learner's 30 minutes.
8. **End.** The incident is resolved in time, resolved late or given up. **Proposed:** a short reveal follows. It shows what happened, the decisive value, a link that opens Discover on a view that shows it, the intended fix, and the guide scenarios from the teaching map. The reveal never comments on what the learner did.

### Fault delivery

All injection runs from `ops-01`, which the learner can't reach. No injector lives on a VM the learner controls.

| Path | How | Used by |
| --- | --- | --- |
| Bot commit | A "teammate" commits to the platform repo, and the reconciler applies it like any other change | Bad release, bad setting, route change, job schedule |
| Traffic | The synthetic customers on `ops-01` change what they send | Abusive client |
| Database | A normal Postgres connection from `ops-01` | A session holding a lock, a dropped index |

The bot-commit path is also the route Break Team still lacks for app and edge faults that can't be injected over SSH. It is realistic too, because most real incidents follow a change.

### What counts as fixed

Copy Break Team's evaluator:

- It runs from `ops-01` through the edge.
- It traces a unique order end to end and confirms it with a read-only database role.
- It requires the SLOs to stay within target for the stability window.
- An empty or garbled check counts as unknown, never as passed.

Each incident adds its own checks for side effects. **Proposed:** a stability window of 2 to 3 minutes, shorter than Break Team's to suit a 30-minute exercise. Measure it.

### Runbooks

Short markdown files in `~/runbooks/` on `desk-01`, opened in the IDE tab. Every run ships all of them.

| File | Covers |
| --- | --- |
| `README.md` | The system: services, what calls what, where things run, how changes reach the system (the repo and the reconciler), and where the logs go |
| `roll-back-a-release.md` | Find the commit that changed a service's image tag, `git revert` it, push, and watch the rollout |
| `change-a-setting.md` | Edit a service setting or the edge configuration in the repo, commit and push |
| `block-a-client.md` | Add a client name to `edge/blocked-clients.txt`, commit and push |
| `end-a-database-session.md` | `SELECT pg_terminate_backend(<pid>);` and how to confirm it ended |
| `add-an-index.md` (slice 2) | `CREATE INDEX CONCURRENTLY` |
| `suspend-a-scheduled-job.md` (later) | Suspend a CronJob through the repo |

Rules for the runbooks:

- Each fits on one screen.
- Placeholders such as `<service>` or `<pid>`, never a value.
- They say how to apply a repair, never how to find what needs repairing. Finding it is Kibana's job.
- Copy follows the contract's copy rules.

### Incident catalog

#### Incident checklist

Every incident must meet all of these before it counts as Done:

1. **Randomized.** Values are drawn from pools, and the seed is recorded privately.
2. **Verified impact.** Real customer impact is confirmed before the page goes out.
3. **The page.** Its text follows design rule 4 and the contract's copy rules.
4. **Findable in Kibana.** The decisive value can be found through contract fields or message text.
5. **The intended fix works.** It resolves the incident within 30 minutes in an end-to-end scenario on real VMs.
6. **A wrong fix fails.** At least one plausible wrong fix is rejected or doesn't help, tested on real VMs.
7. **Side effects.** The incident's side-effect checks are written and tested.
8. **The reveal.** It covers the cause, the decisive value, a Discover link, the fix, and the guide scenarios from the teaching map.

#### First slice: three incidents that need only logs

**Proposed.** Each uses a different decisive field, a different delivery path and a different kind of repair.

**1. A bad release, with a second release as a decoy**

- **Page:** "Checkout requests are failing more than usual since HH:MM."
- **Fault:** a bot commit moves one service to a build with a defect on one path. A minute or two away, another bot commit moves a different service to a healthy new version.
- **What Kibana shows:** failures by `service.version` and `url.path`. The first failure lines up with the bad version's rollout. ES|QL before and after shows that only one of the two releases changed the failure rate.
- **Fix:** `roll-back-a-release.md`.
- **Randomized:** the service, the defective path, the kind of defect (errors or timeouts), the decoy service and the timing.
- **Rejected:** reverting both releases, because the decoy must stay on its new version. A `kubectl set image` without the repo doesn't last, because the reconciler restores the repo's version.

**2. One client overloading orders**

- **Page:** "Checkout is slow and some requests fail since HH:MM."
- **Fault:** one client among about 30 starts calling an expensive endpoint, such as an order export, at a high rate. The orders database pool saturates and everyone's checkout slows down.
- **What Kibana shows:** edge logs carry `client.application.name`. ES|QL or top values compared with the baseline single out the client whose cost rose. The busiest client by volume is a large legitimate partner whose traffic hasn't changed (the "busiest value" decoy from "Server errors after a release"). The overview dashboard's headline error panel is dominated by that partner's routine 4xx responses.
- **Fix:** `block-a-client.md`.
- **Randomized:** the client, the endpoint, the intensity and the decoy partner.
- **Rejected:** blocking the partner, because the evaluator checks the partner's journeys still succeed. Scaling up `orders` doesn't help: each pod adds its own pool against the same database.

**3. A forgotten session holding a lock**

- **Page:** "Placing orders times out since HH:MM. Browsing still works."
- **Fault:** `ops-01` opens a session that looks like a routine tool, with an `application_name` drawn from a pool such as `reconcile-export`, `admin-console` or `stock-sync`. It takes a lock that order writes need and stays idle inside its transaction. Other long-lived sessions are normal: a backup, the worker's pool and a reporting job.
- **What Kibana shows:** with `log_lock_waits` on, Postgres logs each wait with `Process holding the lock: <pid>`. The connection log for that pid gives its application name and when it connected. Surrounding documents around the first wait show it starting.
- **Fix:** `end-a-database-session.md`.
- **Randomized:** the table, the kind of lock, the application name, the pid and the onset.
- **Rejected:** ending the backup session, which must survive. Restarting `orders` doesn't help, because new connections queue behind the same lock.

#### Later incidents

| Incident | Slice | Needs | What Kibana shows | Fix |
| --- | --- | --- | --- | --- |
| Slow query after an index went missing | 2 | Logs (Postgres slow-query log), better with traces | One slow statement pattern, and a maintenance job's log line just before the onset | `add-an-index.md` |
| Retries multiplying calls to a slow dependency | 2 | Traces | Repeated spans per trace against one slow endpoint | Fail over to the other endpoint, or revert the retry change |
| An error that starts deep in the call chain | 2 | Traces and logs | The waterfall shows where the exception started, and the correlated log names the bad setting | Revert or fix the setting |
| A scheduled job running far too often | Later | Logs | Latency rises line up with the job's runs | Revert the schedule |
| One route sent to the wrong upstream | Later | Logs | By count, the busiest path has the most failures. By rate, the broken one fails almost every request | Fix `edge/routes.conf` |

Not planned:

- **Credentials.** Anything that asks the learner to rotate or change a secret.
- **Resource incidents.** Memory leaks, CPU limits and hot instances need metrics, which are out for now.
- **A bad node.** With two worker nodes it is a coin flip, and the five-VM limit leaves no room for a third.
- **Capacity estimation.** Real saturation on a small lab is noisy, and a number isn't a crisp fix.

### Platform checks before building

These are ledger row Q-2.

1. **Idle rule.** Break Team measured that a free-tier session ends after 20 minutes without an open web terminal, and an `http-port` tab doesn't count. Two questions:
   - Does a terminal tab that is open but not in front count?
   - Does the IDE tab, or its built-in terminal, count?

   If a learner can spend 20 minutes in Kibana and lose the session, the incident page has to say so plainly. Paid sessions allow 480 idle minutes, so this matters only for the free tier.
2. **Resource budget.** Design for the paid limits (10 vCPU and 16 GiB). Measure whether Elasticsearch, Kibana, the load balancer, the synthetic customers and the controller fit on `ops-01` at 4 vCPU and 7 GiB, and how Kibana responds through an `http-port` tab. The free tier (5 vCPU and 8 GiB, with larger requests scaled down proportionally) is unlikely to fit. Kibana Guide already asks for more than the free tier's per-VM cap.
3. **Time to page.** Measure boot, Elasticsearch and Kibana readiness, backfill, live baseline, injection and confirmation. Aim for under 8 minutes.
4. **Session length.** Free-tier sessions last at most 60 minutes. Preparation, 30 minutes and the reveal must fit with a margin.
5. **Git server and reconciler.** Their footprint on `ops-01`, and pushing over HTTP from `desk-01`.
6. **IDE.** code-server's memory on `desk-01`, and which folder the IDE tab opens.
7. **Managed database.** `noSSH` on `data-01` with psql from `desk-01` still working, and Postgres logs reaching Elasticsearch with application names and lock-wait details.
8. **Running playgrounds.** Whether the learner can run the guide and the quest at the same time. This affects the guide's link copy.

## Part 2: Kibana Guide

### Remove solo mode

Solo mode covers the seven visible Discover packs. Remove:

- in `learning-service/server.py`: `solo_target`, `solo_progress`, `solo_counts`, `finish_solo` and the `investigate` command
- `SoloCommand` and `SoloFeedback` in the protocol, and their generated samples
- `#solo-note` and `showSolo` in the coach
- `tests/test_solo_challenge.py`
- `solveSolo` and `soloTarget` in the coach audit

After this, the launcher offers demonstration and guided for every visible pack. Leave the older challenge code alone (`request_diagnosis`, `score_session` and the answer form), because the hidden packs still use it.

### Scope: what this plan changes in the hidden packs

Only the packs listed under **Packs to expose** change, and only as far as the exposure checklist requires. Every other hidden pack stays exactly as it is: its scenario file, playbook, rubric, challenge mode and tests. The shared code it relies on may change, as long as the lab stays fully playable (the user's decision, 2026-12-02). A visible pack's own challenge files also stay in place. The launcher simply doesn't offer challenge mode for visible packs.

### UI routes of the candidate packs

The inclusion rule is judged on what each pack's demonstration and guided modes do in the UI. That is the list of commands its playbook drives, not its topic. Every pack extends one shared playbook per surface, and some add steps of their own:

| Pack | UI route (playbook commands) | Unique among the candidates? |
| --- | --- | --- |
| `active-alert-triage` | Open the alert, read its reason, open its source events | Yes. No other pack uses the Alerts UI |
| `dashboard-incident-triage` | Set the time, click a value to filter every panel, open the panel's underlying data | No. Identical to the drilldown pack |
| `dashboard-drilldown-to-evidence` | Set the time, click a value to filter every panel, open the panel's underlying data | Yes. The dashboard route itself |
| `dashboard-panel-inspection` | Set the time, click a series, open **Inspect** on the panel and read its request | Yes. The Inspect flyout |
| `esql-top-failing-routes` | Switch the query language to ES\|QL, run a query in the ES\|QL editor, read the first result row | Yes. None of the seven visible Discover packs uses ES\|QL |
| `esql-before-after-deploy` | The same three steps. Only the query differs | No |
| `esql-cross-service-summary` | The same three steps. Only the query differs | No |
| `slow-dependency-trace` | Choose the service, open the transaction group, choose a trace sample, select a span in the waterfall | Yes. The APM route itself |
| `trace-error-propagation` | The same four steps, reading a different span | No |
| `retry-amplification` | The same four steps, reading a different span | No |
| `trace-log-correlation` | The same first three steps, then the trace's correlated **Logs** tab | Yes. Trace-to-log correlation |
| `slow-payments` | KQL and expanding a document in Discover | No. The visible Discover packs already show both |

Where packs share a route, the plan keeps the one that fits the shared contract and the quest best. `dashboard-drilldown-to-evidence` uses `service.name`, while `dashboard-incident-triage` uses `cloud.region`, which isn't a contract field. `esql-top-failing-routes` ranks groups by failures, which is what the client-overload and wrong-upstream incidents need. `slow-dependency-trace` is the simplest walk through the waterfall.

### Packs to expose

| Pack | Launcher title | Surface | Why the quest needs it | Ledger row |
| --- | --- | --- | --- | --- |
| `active-alert-triage` | "Triage an alert you're not familiar with" | Alerts | Every incident starts with a firing alert among routine ones | G-2 |
| `dashboard-drilldown-to-evidence` | "Drill down from a dashboard spike" | Dashboard | From the overview dashboard to the documents behind a spike | G-3 |
| `dashboard-panel-inspection` | "Inspect a panel that looks normal" | Dashboard | The trap panel in the client-overload incident (the guide's panel counts too little, the quest's counts 4xx and 5xx together: either way, read what a panel counts) | G-3, G-14 |
| `esql-top-failing-routes` | "Rank failing routes with ES\|QL" | ES\|QL | Totals per client or per version, and failure rate against failure count | G-4 |
| `slow-dependency-trace` | "Find a slow dependency in a trace" | APM | Slice 2: reading the waterfall for slow queries, slow dependencies, retries and errors | G-7 |
| `trace-log-correlation` | "Correlate a trace with its logs" | APM | Slice 2: from a trace to the log that explains it | G-7 |

### How the quest mirrors the six

Each of the six added scenarios is mirrored by quest incidents that need its UI. The seven current scenarios are mirrored too, through the teaching map, without any change to them.

| Guide scenario (ledger row) | Quest incidents that need its UI (ledger row) |
| --- | --- |
| "Triage an alert you're not familiar with" (G-2) | Every incident: the page arrives as a firing alert among routine ones (Q-6, then Q-10 to Q-12 and Q-15) |
| "Drill down from a dashboard spike" (G-3) | Every incident: from the overview dashboard to the documents (Q-6, then Q-10 to Q-12 and Q-15). Also the later scheduled-job incident (Q-16) |
| "Inspect a panel that looks normal" (G-3, G-14) | One client overloading orders: the headline panel counts 4xx and 5xx together (Q-11) |
| "Rank failing routes with ES\|QL" (G-4) | A bad release (Q-10), one client overloading orders (Q-11), and later the wrong-upstream route (Q-16) |
| "Find a slow dependency in a trace" (G-7) | All three slice 2 incidents: slow query, retries, error deep in the chain (Q-15) |
| "Correlate a trace with its logs" (G-7) | An error that starts deep in the chain (Q-15) |

### Packs that could qualify with a rework

Each of these duplicates an exposed pack's route today. Its own catalog entry already claims a skill that its route doesn't show. Reworking the route to show that skill would give it unique UI, and would make it worth exposing. Decided on 2026-12-02: `esql-before-after-deploy` is reworked and exposed (G-8). The other three wait until a quest incident needs their UI: a control on the overview dashboard (Q-6) for `dashboard-incident-triage`, and the slice 2 incidents (Q-15) for the two APM packs.

| Pack | Skill its catalog entry claims | Unique UI a rework would show | Quest use |
| --- | --- | --- | --- |
| `esql-before-after-deploy` | Time bucketing | `STATS … BY BUCKET(@timestamp, …)` and the chart Discover draws from ES\|QL results (to verify in 9.5.2) | Bad release: the failure rate over time, split by version |
| `dashboard-incident-triage` | Controls | A dashboard control (an options list) that filters every panel | The overview dashboard could carry a service control |
| `retry-amplification` | Critical path | The waterfall's critical-path view | Retries multiplying calls |
| `trace-error-propagation` | Errors | The APM error views: the error group and its occurrences | An error that starts deep in the chain |

### Packs that stay hidden and unchanged

| Pack | Why |
| --- | --- |
| `cpu-saturation`, `memory-leak-and-restarts`, `hot-instance-imbalance` | Metrics are out for now |
| `capacity-throughput-saturation` | Metrics-based, and no matching quest incident |
| `esql-cross-service-summary` | Same route as `esql-top-failing-routes` |
| `slow-payments` | Its UI is already shown by the visible Discover packs |
| `esql-before-after-deploy`, `dashboard-incident-triage`, `retry-amplification`, `trace-error-propagation` | Same route as an exposed pack, unless reworked (G-8) |

### Exposure checklist

A hidden pack counts as exposed when all of these hold:

1. **Visible.** It appears in the launcher with demonstration and guided. The launcher lists the catalog's `track: mvp` packs, so the pack gets that tag.
2. **Up to current standards.** It meets the standards the visible packs have gained since November, wherever it doesn't already. Record in the ledger row which ones needed work:
   - briefings with a clock time and "N minutes ago"
   - the investigation process rules: baseline before "background noise", start from the failures, an explicit reason for the first field, and the debrief as a short "We…" story
   - fresh values between runs
   - cards that show rather than describe
   - coach placement near the action
3. **Contract fields.** Its decisive fields are contract fields. For the APM packs, they are the APM UI's own concepts: services, transactions and spans.
4. **Verified.** It passes the coach highlight audit on the current build in both modes, and it is added to the live fault matrix. Its gremlin run happens in the plan's final gremlin session (G-13), not with the row that exposes it.
5. **Copy.** Its copy passes the plain-language lint.
6. **Quest link.** Its guided debrief ends with the quest link, once G-5 is live.
7. **Honest skills.** Its catalog `skills` list only what its demonstration and guided routes actually show. For example, `esql-top-failing-routes` lists calculated fields, but its query has no `EVAL`. Either add an `EVAL` for the failure rate, which the quest's rate-against-count decoy uses, or drop the skill.

### Why these packs, and not others

The hidden packs are a sound basis for the investigation half of a quest incident. Each asks a realistic on-call question, and each exposed pack maps onto a real fault in the quest's shop with a platform repair.

Their data doesn't carry over to the quest. They run on seeded events whose messages were written for the exercise, such as `dashboard drilldown evidence`. The quest's evidence has to come from the running shop, because its faults are real and its evaluator measures real recovery.

| Surface | What it adds to the quest's realism | Cost in the quest | Plan |
| --- | --- | --- | --- |
| Alerts | The page arrives the way it does on call: one firing rule among others that are noise or have already recovered. The biggest gain for the smallest cost | Rules over the log data, which work with security off in 9.5.2 | Slice 1 |
| Dashboards (Lens) | Fast triage, a drill-down into Discover, and a misleading panel as a realistic trap | Saved objects only | Slice 1 |
| ES\|QL | Totals, rates and comparisons, which make the decoys work. Its UI (language switch, editor, results table) appears in no visible Discover pack | Nothing beyond logs | Slice 1 |
| APM and traces | New kinds of incident: latency, slow dependencies, retries, errors that start deep in the chain. A log-only catalog can't express these | OpenTelemetry in three languages, a collector or APM Server, and more memory on `ops-01` | Slice 2 |
| Infrastructure (metrics) | Resource incidents | A collector on every node, and incidents that `kubectl` shortcuts | Out for now |

What improves for the learner:

- **A realistic start.** A real shift rarely starts in Discover. It starts with an alert and a dashboard and ends in Discover or ES|QL.
- **Variety.** A log-only catalog becomes guessable after a few runs ("it's always top values on some field"). Traces bring incidents that need different instincts.
- **Several valid routes.** A dashboard drill-down, Discover with top values and an ES|QL table can all reach the same value. That suits a lab that never judges the path, and lets learners use what they are best at.
- **A reason to learn each surface.** "You'll need this in the quest" is a better reason to do a demonstration than the demonstration alone.

What it costs:

- **Fairness.** An incident must never need a surface the guide hasn't taught. The release gates enforce this.
- **Load.** Every pipeline in the quest costs memory, boot time and verification work.
- **Page weight.** More surfaces means more Kibana apps loading through a remote iframe.

## Ledger: Kibana Guide

Agent works in `/home/adam/projects/kibana-guide`. Status as of 2026-12-09.

Most of this ledger is G-2, G-3, G-4 and G-7, which add the six scenarios. G-1 is the only change to the seven current scenarios, apart from G-10's timing fix. G-8 to G-11 come from the user's decisions of 2026-12-02 (see Decisions). G-12 is a coach fix that G-10's gremlin runs found (2026-12-02). G-13 is the one extensive gremlin session at the end of the plan (the user's decision, 2026-12-02): no other row runs gremlin rounds. G-14 is the user's review of 2026-12-04. G-15 is the score-based quest recommendation (the user's decision, 2026-12-07). On 2026-12-09 the user held back the quest link (G-5, G-15) until they say the quest is ready.

| ID | Work | Status | Depends on | Done when |
| --- | --- | --- | --- | --- |
| G-1 | Remove solo mode, as listed in Part 2 | Done | — | The solo code is gone, the launcher offers demonstration and guided for every visible pack, the test suite passes, and the coach audit passes for the seven current packs in both modes. Nothing else in those packs' files changes. **Evidence (2026-12-01, committed in `ef25482`):** the solo parts of commit 7f05aab are reversed, and `server.py` matches its version before that commit. The launcher offers Demonstration and Guided practice only. No pack file changed. `python -m unittest discover -s tests`: 250 OK. `node --test`: 150 OK. Coach audit at 1440×900: 14/14 cases, 0 findings (7 packs × demonstration and guided), `recordings/audit/g1-solo-removed` |
| G-2 | Expose `active-alert-triage` | Done | G-1 | It meets the exposure checklist. **Evidence (2026-12-02, committed in `2841230`):** `track: mvp`, listed first of the six. Standards that needed work: the briefing names the rule and asks whether customers are affected now. The copy was rewritten to the process rules (a reason for the first choice, nothing claimed before it is on screen, the debrief as a "We…" story) and to show rather than describe. Contract fields: `service.name`, `event.outcome`, `url.path`. The shared fixes it needed are under "Shared groundwork" and "Coach fixes from the gremlin runs" in the handoff notes. Verified: coach audit 6/6 cases, 0 findings (`recordings/audit/v3-active-alert-triage`). Gremlin, both scopes, 8/8 episodes (`recordings/gremlin/v3-active-alert-triage-*`), and the round-2 failure passes on replay (`recordings/gremlin/replay-8`). Live fault matrix 6/6. Still open, not required: routine alerts (see the handoff notes) |
| G-3 | Expose `dashboard-drilldown-to-evidence` and `dashboard-panel-inspection` | Done | G-1 | Each meets the exposure checklist. **Evidence (2026-12-02, committed in `2841230`):** both `track: mvp`. Standards that needed work, in both: the scope step's window comes from the report's clock time (the demonstration types a fixed start). Isolate says "start from the failures", with an explicit reason for the first split. Evidence claims only what is on screen. The debrief is a "We…" story, and the briefing says 4 to 5 minutes ago. In the drilldown pack also: the "a orders" article, and reasoning for the scope step. **The panel pack is rebuilt** as the quest's trap panel (Q-11). Its new `service-health-overview` dashboard has a Failed requests panel that counts status codes from 400 up, and a 5xx events over time panel that counts from 500 up. The run's failures are 4xx (429, 403, 404 or 409), so the panels disagree, and Inspect on Failed requests shows the range. It replaces `payments-overview`, which no other pack used. Contract field: `http.response.status_code`. **The user accepted the rebuild (2026-12-02).** Verified: coach audit 6/6 cases each, 0 findings (`recordings/audit/v3-dashboard-*`, and `v5-dashboard-drilldown-to-evidence` after the last coach fix). Gremlin, both scopes, 7/8 episodes each in round 3 (`recordings/gremlin/v3-dashboard-*`). Every failed episode from rounds 2 and 3 passes on replay with the fixes (`recordings/gremlin/replay-8`). Live fault matrix: drilldown 6/6, panel 4/4 |
| G-4 | Expose `esql-top-failing-routes` | Done | G-1 | It meets the exposure checklist. **Evidence (2026-12-02, committed in `2841230`):** `track: mvp`. Honest skills (item 7): the query now has `EVAL failure_rate = ROUND(100.0 * failures / total, 1)` and sorts by it. Each run seeds a decoy route with more failures but a lower rate, the quest's rate-against-count decoy. The brief, briefing, steps and conclusion were rewritten around the rate. Verified: coach audit 6/6 cases, 0 findings (`recordings/audit/v5-esql-top-failing-routes`). Gremlin, both scopes: 8/8 episodes in the last round (seed 101, `recordings/gremlin/v5-esql-top-failing-routes-*`). The one round-4 failure, an Inspector left open over a hidden results table, is fixed (`recordings/gremlin/v5-esql-top-failing-routes-*`). Earlier rounds' failures pass on replay (`recordings/gremlin/replay-8`, `replay-9`). Live fault matrix 6/6 |
| G-5 | Quest link: a launcher card, and a link at the end of each guided debrief | Blocked | G-1. Goes live after Q-13 records the quest's URL, and once the user says the quest is ready (2026-12-09) | Opens the quest's playground page in a new tab, including from the iximiuz pane. Built behind a setting until the URL exists. It lives in the shared launcher and debrief code, with no change to any scenario's files. **Built and tested (2026-12-01, committed in `ef25482`). Waiting only for Q-13's URL.** The setting is `KIBANA_QUEST_URL`, read by `browser-telemetry` and `learning-service`. It is empty in `docker-compose.yml` and `iximiuz/start-lab.sh`, so nothing shows. To go live, set it in `start-lab.sh` and publish. Tests: `tests/test_quest_link.py`, `guided-debrief.test.mjs`, and an audit check (`quest_link`). With a stand-in URL, a COOP same-origin pane opened the card's page in a new tab, and a guided run showed the link (`recordings/audit/g5-quest-link-2`). **Set 2026-12-03 (not committed yet):** the release gate is open (Q-13 published quest `v1` with the lock incident, Q-12, and the Links line records its page). `iximiuz/start-lab.sh` now writes `KIBANA_QUEST_URL=https://labs.iximiuz.com/playgrounds/kibana-quest-6f3e22af`. `docker-compose.yml` still defaults to empty, so the local stack shows the link only when `.env` sets it. The test `test_the_published_lab_links_to_the_quest_page_the_contract_records` pins the URL. Checked live with the real URL: the page answers 200. In a COOP same-origin page that frames the launcher, as the iximiuz pane does, the card shows with that URL (`target="_blank"`, `rel="noopener"`), and a click opens "Kibana Quest Playground \| iximiuz Labs" in a new tab while the launcher stays put (`recordings/audit/g5-quest-live`, screenshots of both). Coach audit, guided at 1440×900, `discover-time-window` and `active-alert-triage`: 2/2 cases, 0 findings, and the `quest_link` check confirmed each debrief's link opens that URL (`recordings/audit/g5-quest-live/audit`). Python 260, node 208. **Published (checked 2026-12-07):** the URL in `start-lab.sh` and its test were committed in `d7615ae` (2026-12-03). Every rootfs since was built after it: `elk-guide-rootfs` `v16` to `v19`, then `ghcr.io/lpmi-13/kibana-guide-rootfs:v1` on the renamed playground `kibana-guide-4b932cb4` (`b7f72a6`, 2026-12-07). Both playground pages answer 200, and the `v1` image pulls anonymously. **Left:** see the launcher card and a guided debrief's link from the real `kibana-guide-4b932cb4` playground's Lab launcher pane, then mark this row Done. G-15 changes the debrief's quest section next. **Held back (2026-12-09, not committed yet):** the user decided that the guide doesn't link to Kibana Quest until they say it is ready (see Decisions). `iximiuz/start-lab.sh` now writes an empty `KIBANA_QUEST_URL`, so a lab built from it shows neither the launcher card nor the debrief's quest section. The published rootfs, `kibana-guide-rootfs:v4` (`iximiuz/versions.sh`), was built with the URL, so the live playground keeps the link until the user publishes the next rootfs. `test_the_published_lab_hides_the_quest_link_until_the_quest_is_ready` in `tests/test_quest_link.py` pins the empty value. The link code, its other tests and the audit's `quest_link` check are unchanged, behind the setting. Python suite: 268 OK. **Blocked on** the user's word that the quest is ready. Then set the URL from the Links line, update that test, publish, and do the check under Left |
| G-6 | Publish a guide version with G-1 to G-4 | Done | G-1 to G-4 | The published rootfs version is recorded in this row. This opens the release gate for quest slice 1. **2026-12-02:** the user committed G-1 to G-4 (`2841230`, "Introduce new scenarios and remove challenge mode"), then published rootfs **`ghcr.io/lpmi-13/elk-guide-rootfs:v13`** and pointed the manifest at it (`47c998b`, "Bump rootFS versions"). The user does the manual QA themselves. Slice 1's release gate is open |
| G-7 | Expose `slow-dependency-trace` and `trace-log-correlation`, and publish | Done | G-1 | Each meets the exposure checklist, in a published version recorded in this row. This opens the release gate for quest slice 2. **Evidence (2026-12-02, committed by the user in `a7c9e17`):** both `track: mvp`, after the ES\|QL pack, so the launcher lists 13. Standards that needed work, in both: the briefing gives the clock time and says 4 to 8 minutes ago, and the signal starts before that. Each service now has a healthy transaction group of its own (`peer`, seeded through `noise_cycles`), so "the slowest" or "the only failing" group is a real choice. The generic noise leaves the incident's service out, and the slow pack lost four dependency spans that sat outside any trace. Full `goal_overrides`: an explicit reason for each choice, evidence that claims only what is on screen (the group step rings the Latency distribution or the new Failed transaction rate chart, `kibana.apm_failed_rate_chart`), and the debrief as a "We…" story. Honest skills (item 7): `trace-log-correlation` dropped `time-context` and `document-details`, which its route never shows. Contract fields (item 3): the APM UI's own services, transaction groups and spans, and a trace's own logs by `trace.id`. Verified: coach audit 12/12 cases, 0 findings (`recordings/audit/g7-final`). Gremlin, both scopes, seeds 41 and 71: 32/32 episodes (`recordings/gremlin/g7-r2-s*`). The 7 episodes the first round failed pass on replay (`recordings/gremlin/g7-replay-*`), after the APM coach fixes in the handoff notes. Live fault matrix 6/6 each. Regression, demonstration and guided at 1440×900: the hidden APM packs and the four dashboard packs pass, 12/12 cases, 0 findings (`recordings/audit/g7-regression`). **Published 2026-12-02:** the user published rootfs **`ghcr.io/lpmi-13/elk-guide-rootfs:v14`** and pointed `iximiuz/versions.sh` and `iximiuz/manifest.yaml` at it (`4056dd3`, "Bump rootFS"). The user does the manual QA themselves. Slice 2's release gate is open |
| G-8 | Rework `esql-before-after-deploy` to show time bucketing, and expose it | Done | G-1 | Its route runs a `STATS … BY BUCKET(@timestamp, …), service.version` query and reads the chart Discover draws from the ES\|QL result, so the failure rate over time is split by release. Verify first, in 9.5.2, that Discover draws that chart. If it doesn't, stop and tell the user. Today the pack's catalog skills claim `time-bucketing`, but its query (`variables.query` in its `playbook.json`) has no `BUCKET`. It meets the exposure checklist and gets `track: mvp`, so the launcher lists 14. A contract change log row proposes it for the teaching map's "bad release" row, for the user to approve. Quest use: a bad release (Q-10). **The other three reworks** (`dashboard-incident-triage`, `retry-amplification`, `trace-error-propagation`) stay hidden and unchanged until a quest incident needs their UI (decided 2026-12-02). **Evidence (2026-12-02, committed by the user in `777dd0e`, published in rootfs `v15`, G-11):** checked first in 9.5.2: Discover draws a Lens bar chart (`xyVisChart` in `unifiedHistogramChart`) from an ES\|QL result grouped `BY BUCKET(@timestamp, 1 minute), service.version`, one series per release, with a legend. The pack is rebuilt around that chart (scenario v4). Each run draws the service, the two releases, the failure status and a `timing` of rollout and noticed times. The noticed choices are the briefing's (9, 13 or 19 minutes ago), and the rollout comes 5 minutes earlier. The old release serves through the whole hour and fails none of its requests. The new release serves from the rollout and fails every request (`signal_starts_at_oldest` puts its first request at the rollout). Both keep serving for 15 minutes after the run is created, so a run prepared ahead still shows bars up to now. The briefing gives the rollout's clock time and names the service, not the release. The route switches to ES\|QL, then runs `FROM … \| WHERE service.name == … \| STATS requests = COUNT(*), failures = COUNT(*) WHERE event.outcome == "failure" BY minute = BUCKET(@timestamp, 1 minute), service.version \| EVAL failure_rate = … \| KEEP … \| SORT failure_rate DESC, minute \| LIMIT 200`. Its result card rings the chart (new target `kibana.esql_chart`). The last step reads the top row: the new release in the rollout minute, at 100. Guided practice requires `BUCKET`, `EVAL` and the release field in the query. Latency was dropped, because a second measure draws a second series for each release. `LIMIT 200` keeps Kibana's "No limit defined" warning off the editor. Honest skills (item 7): `esql`, `time-bucketing`, `conditional-aggregation`, `calculated-fields`. Standards that needed work: all of them (clock times in the briefing, a reason for each choice, evidence that claims only what is on screen, a "We…" debrief, fresh values). Contract fields: `service.name`, `service.version`, `event.outcome`. `track: mvp`, after the other ES\|QL pack, so the launcher lists 14. One shared change: `kibana.esql_first_result` rings the whole first row of an ES\|QL grid (`[role='row'][data-grid-row-index='0']`), not one cell. Before, the coach card covered the minute the card named. The one-group ES\|QL packs show a cascade, which matches first, so they are unchanged. Verified: coach audit 6/6 cases, 0 findings, both viewports and speeds (`recordings/audit/g8-esql-before-after-deploy-2`). Regression for the selector change: `esql-top-failing-routes` and `esql-cross-service-summary`, demonstration and guided at 1440×900, 4/4 cases, 0 findings (`recordings/audit/g8-esql-regression`). Live fault matrix 6/6: five keys that cover every choice, and the replay. Its declared wrong answer is the run's old release (a declared distractor may now name a drawn value). Tests: `test_the_release_comparison_charts_one_release_failing_from_its_rollout` (24 seeds) in `tests/test_randomization.py`, `test_esql_release_comparison_charts_each_release_failure_rate_by_minute`, and the pack's challenge case in `tests/test_pack_rules.py`. Python 259 (the known flaky randomization test aside), node 190, protocol check. README, PLAN.md and FULL_SCENARIO_PLAN.md now say fourteen. The user approved the teaching map row on 2026-12-02, and it is applied to the teaching map and the field names table. Its gremlin round is in G-13. See the G-8 notes |
| G-9 | Routine alerts in `active-alert-triage` | Done | G-2 | Each run has, beside the incident's rule, at least one routine rule named for a symptom that isn't a customer issue. One fires on harmless noise, and a second that has already recovered is welcome if Kibana 9.5.2 runs it reliably. The first step picks the incident's alert for an explicit reason drawn from the briefing's symptom, and the drift note for opening the wrong alert can happen. It meets the exposure checklist again. **Evidence (2026-12-02, committed by the user in `f1b8b3b`):** each run has two routine rules beside the incident's, drawn per run (the `routine` parameter, four names each). One is still active on harmless warnings (Slow report export, Deprecated API in use, Backup running long, Price cache warnings). The other fired once and has recovered (Search index backlog, Image resize backlog, Batch import retries, Feed sync delayed). Their events are successful warnings (`log.level: warn`, `event.outcome: success`), so the incident's alert counts and opens exactly what it did before. `create_alert_rule` takes each rule's own `query`, and `exclude_previous_hits` for the recovered one: Kibana's `excludeHitsFromPreviousRun`, which its own rule form checks by default (verified 9.5.2: Recovered one check after Active, and it stays so). The Alerts page lists only active alerts by default, so the run opens it with its Status control cleared (`_a` in `starting_view.path`, verified 9.5.2). Readiness waits for every rule: `kibana_rule_ready` for the active routine rule, and a read of Kibana's own alerts index (`es_count`) for the recovered one. Deleting the run's Space deletes every rule (verified 9.5.2). Copy: the first step's demonstration names the two routine alerts and why they are left aside. Isolate and inspect now check which alert they are on (`selected_value`), with drift notes for a routine alert's details or events. In guided practice a drift note shows in the step's check-in. Coach fixes (alert pack only): Show me closes a routine alert's flyout, or leaves its page, and opens the page's alert (`reopenAlert`). The way back to the Alerts page keeps the run's own view (`homeSearch`). The observer names the alert for the details page, its history tab and View in Discover, takes a row's More actions menu as opening no alert, and no longer reports the summary's source link as an alert. Verified: coach audit 6/6 cases, 0 findings (`recordings/audit/g9-active-alert-triage`). A scripted guided learner who opens a routine alert at each step: drift every time, no step completed, and Show me recovers each step, on three keys (`recordings/audit/g9-wrong-alert`). Gremlin, seeds 41 and 71, both scopes: 15/16 episodes (`recordings/gremlin/g9-s*`). The one failure was a harness race, fixed in `audit/session.mjs`, and it passes on replay (`recordings/gremlin/g9-replay-1`). Live fault matrix 6/6. Tests: 256 Python, 183 node, protocol check |
| G-10 | Incident timing in the visible packs whose briefing reports the problem before its first failure | Done | G-1 | In every run, the briefing's noticed time comes after the first failure the learner can see. **Cause, found 2026-12-02:** a pack without a `timing` parameter has its failures seeded over the last 10 minutes (the controller's default `signal_window_seconds`, 10 to 600 seconds), but some briefings report the problem as noticed earlier (`observed_minutes_ago` in `learning/incident-briefings.json`): `http-error-regression` up to 12 minutes ago, `rare-error-signature` up to 18. By the same arithmetic, `schema-drift-data-quality` (up to 21) and `log-pattern-noise-reduction` (up to 17) look affected too, so check them as well. **Suggested fix:** a drawn `timing` with the onset before the noticed time, as `auth-rejection-surge` and `deployment-version-regression` have, so the briefing, the seeded data, the coach's window and the grader agree by construction. Only these packs' timing, and copy that states it, changes (the user's exception, 2026-12-02). Verified by the coach audit, gremlin and the live fault matrix for each changed pack. **Evidence (2026-12-02, committed by the user in `f1b8b3b`):** all four were affected. With the committed pack files, the briefing came before the first failure in 17 of 30 seeds of `http-error-regression` and 30 of 30 in the other three. Each of the four now draws `timing`: `noticed`, `first` (one minute earlier) and `first_seconds`. Its noticed choices are its briefing's `observed_minutes_ago` choices, so no copy changed. Its `seeded_events` take `signal_window_seconds: [10, first_seconds]` and a new controller flag, `signal_starts_at_oldest`, that puts the earliest failure exactly at `first`. The flag still takes the random draw, so every other value stays as it was. In `log-pattern-noise-reduction` the failure-WARN flood's `interval_seconds` follows the timing too (`flood_interval_seconds`), so the flood starts after the first failure. The coach's window, from the five-minute mark before the noticed minute, holds the first failure in every run. Verified: `test_every_briefing_reports_the_problem_after_its_first_failure` in `tests/test_randomization.py` (all seven Discover packs, 24 seeds each). Tests: 257 Python, 183 node. A live probe of 12 runs, one for each noticed choice of each pack: the first failure in Elasticsearch came one minute before the noticed time and inside the coach's window. Coach audit 24/24 cases, 0 findings (`recordings/audit/g10-timing`), and each pack's smallest variant 2/2 (`recordings/audit/g10-timing-small-*`). Live fault matrix: http 44/44, schema 5/5, rare 8/8 (each with replay), log 8/8, after three fixes to the matrix tool (see the G-10 notes). Gremlin, seeds 41 and 71, both scopes: 62/64 episodes (`recordings/gremlin/g10-s*`). Both failures have one cause, an older coach gap that has nothing to do with timing, now G-12 |
| G-11 | Publish a guide version with G-8 to G-10 | Done | G-9 and G-10, and G-8 if it is done | The user publishes the rootfs, and the version is recorded in this row. G-9 and G-10 may ship before G-8. Never run `iximiuz/publish-rootfs-image.sh` without the user's go-ahead. **2026-12-03:** the user committed G-8, G-12 and G-13 (`777dd0e`, "Fix more issues found by the gremlin", which includes `kibana/kibana.yml`'s Background searches setting), after G-9 and G-10 (`f1b8b3b`). Then they published rootfs **`ghcr.io/lpmi-13/elk-guide-rootfs:v15`** and pointed `iximiuz/versions.sh` and `iximiuz/manifest.yaml` at it (`4f49652`, "Bump rootFS to v15"). The user does the manual QA themselves. The bad-release incident's guide scenarios (the teaching map row, with G-8's "Compare before and after a release") are now all in a published guide version |
| G-12 | A data-view demonstration recovers when Discover was switched to ES\|QL | Done | G-10 | A demonstration or a guided Show me on a data-view Discover step brings Discover back to the run's data view, with the earned query and filters, and the step completes. A step of a pack whose own route has switched to ES\|QL is left in ES\|QL. **Found 2026-12-02 by G-10's gremlin runs:** with seed 41 in the expanded scope, the first action clicked "Query in ES\|QL" (`select-text-based-language-btn`) during the demonstration's first step, in both `http-error-regression` and `log-pattern-noise-reduction`. Every later data-view step (Top values, the KQL bar) then failed at every Try again for 10 minutes, and the demonstration never reached its debrief. A learner who clicks that button does the same, in any data-view Discover pack. No earlier round clicked it on a data-view pack. Nothing recovers it today: the Discover adapter has no `returnHome`, and `restoreDiscoverState` keeps an ES\|QL query. The reverse case is handled (`switch_query_language` that finds ES\|QL mode, in `adapters/discover.js`). Details, a suggested fix and how to verify it are in the G-12 notes. The user decided (2026-12-02) to keep this out of G-10 and hand it to a fresh session. It may ship with G-11 if it is done first. **Evidence (2026-12-02, committed by the user in `777dd0e`, published in rootfs `v15`, G-11):** the earned search names Discover's query language. `restore_state` and `result_state` carry `language`: `kql` from the start, and `esql` once a completed step switched to ES\|QL or ran an ES\|QL query (`apply_reference` in `learning-service/server.py`, `RestoreState.language` in `protocol.d.ts`). Before a demonstrated step or a Show me, and while a result card is up, a step that expects `kql` and finds Discover in ES\|QL mode is taken back to the run's data view (`searchDiffersFrom` and `restoreSearch` in `content-script.js`, `esqlInsteadOfDataView` and `leaveEsql` in `kibana-adapter.js` and `adapters/discover.js`). Then the earned query, filters and window go back as before. A step that switches to ES\|QL itself is left alone, and so are the ES\|QL packs' later steps. The card reads "This step uses the data view, not ES\|QL. Switching Discover back…". How Discover is switched back is in the G-12 notes. Tests: `kibana-coach/test/esql-return.test.mjs`, a content-script test in `demo-pause.test.mjs`, and `test_the_earned_search_names_the_query_language_the_earlier_steps_left` in `tests/test_guided_feedback.py`. Python 258 (the known flaky randomization test aside), node 190, protocol check. Both episodes pass on replay (`recordings/gremlin/g12-replay-http`, `g12-replay-log`). Coach audit, the seven Discover packs and `esql-top-failing-routes`, demonstration and guided at 1440×900: 16/16 cases, 0 findings (`recordings/audit/g12-discover-esql`). A scripted check switches to ES\|QL partway through a run (`recordings/audit/g12-esql-check`): guided Show me at a later step brings back the data view with the earned pills and query (http step 3, log step 3), a KQL step types its own query from there (log step 4), and a demonstration's result card puts the data view and its search back (http step 4, auth step 3). Each run reaches its debrief. Regression audit of the hidden packs that share the code, demonstration and guided at 1440×900: `dashboard-incident-triage`, `capacity-throughput-saturation`, `esql-before-after-deploy` (before G-8 reworked it), `esql-cross-service-summary`, `trace-error-propagation`, `retry-amplification` and `slow-payments`, 14/14 cases, 0 findings (`recordings/audit/g12-hidden-regression`). Its gremlin round moves to G-13 |
| G-13 | One extensive gremlin session, at the end of the plan | Done | G-8 and G-12, and any later row that changes the guide | The user decided on 2026-12-02 that gremlin rounds run once, at the end, not after each row. Every pack the launcher lists, in demonstration and guided, in both scopes (baseline and expanded), with seeds 41 and 71 at least, plus seeds that reach UI new since the last rounds (G-8's chart, G-9's routine alerts, G-12's switch back from ES\|QL), on the current build. Every failed episode is fixed and passes on replay, and the evidence is recorded in this row. **Known failure waiting for it:** with seed 41 in the expanded scope, a guided `discover-time-window` learner set the field list's type filter and hid the field list (`dscHideSidebarButton`), and Show me then couldn't find its field on the `endpoints` step, twice. `revealField` in `adapters/discover.js` clears the field search and opens collapsed groups, but not a type filter or a hidden field list. Replay: `recordings/gremlin/g12-s41-discover-time-window-expanded/discover-time-window_guided_seed-41_episode-0` (keep it, and its `trace.zip`, until then). That round was stopped after its first pack, when the user moved gremlin rounds to this row. **Progress (2026-12-02):** that failure is fixed before the session. The reload had already cleared the learner's type filter, so the hidden field list was the cause. `revealField` now brings back a hidden field list (`dscShowSidebarButton`) and clears a field type filter (its badge counts the types chosen, and its popover has `fieldListFiltersFieldTypeFilterClearAll`, verified 9.5.2), before it looks for the field. Test: `Show me brings back a hidden field list and clears a field type filter before previewing a field` in `discover-filters.test.mjs`. The episode passes on replay (`recordings/gremlin/g13-replay-time-window`). The session runs the 14 launcher packs, seeds 41 and 71, both scopes, 2 episodes per mode (`recordings/gremlin/g13-s<seed>-<pack>-<scope>`). **Found in the session:** (1) `deployment-version-regression`, guided, seed 41, expanded: a gremlin opened Discover's More → Background searches (a technical preview). Kibana's list of searches fails with security off (500 from `internal/session/_find`, "validationFilterKuery", the same when called inside the Kibana container, verified 9.5.2), and Kibana shows "Failed to refresh the page!". Fixed in `kibana/kibana.yml`: `data.search.sessions.enabled: false`, which hides the button in Discover and Dashboards (the button shows only when `data.search.isBackgroundSearchEnabled`, which is that setting). Kibana logs one deprecation warning at start. Checked: the More menu no longer lists it, and Discover still searches with no 5xx. The episode passes on replay (`recordings/gremlin/g13-replay-deployment-bgsearch`). Episodes before the change ran with the button on (2) `esql-top-failing-routes`, demonstration, seed 41, expanded: while the switch step's result card was up, a gremlin pressed "Switch to Classic", then "Discard and switch". The next step (`enter_esql`) waited for the ES\|QL editor at every Try again, for 10 minutes. The reverse of G-12: nothing took an ES\|QL step back from the data view. Fixed in shared code: the earned search (`restore_state`, `result_state`) now carries `esql`, the query the earlier steps left in the editor (`FROM lab-<run id>` after the switch, the step's pipeline after `enter_esql`, protocol field added). An ES\|QL step, or its result card, that finds Discover on a data view runs that query again through `_a` (`returnToEsql`), leaving the data view's filters, columns and sort, then puts the earned window back. Checked first in 9.5.2: an `_a` with `dataSource:(type:esql)` and the query switches Discover in place, with no dialog, from the run's saved search and from the ad hoc data view "Switch to Classic" opens. Tests: `test_the_earned_search_carries_the_es_ql_query_the_earlier_steps_left`, four in `esql-return.test.mjs`, one in `demo-pause.test.mjs`. The episode passes on replay, and its events show the coach putting ES\|QL back about a second after Discard (`recordings/gremlin/g13-replay-esql-expanded`). (3) `esql-top-failing-routes`, demonstration, seed 41, baseline: "the result card was shown while Discover was still searching". A harness false positive: the gremlin changed the window after the card appeared, and the check, 1.2 s later, caught the search that change started (its screenshot shows the new window). The harness now notes a busy Discover when the gremlin acted after the card appeared (`learnerActedAt`). The audit, which has no gremlin, still fails it. Passes on replay (`recordings/gremlin/g13-replay-esql-baseline`). (4) `esql-before-after-deploy`, demonstration, seed 41, expanded: "the step changed pages but its result was not explained on the destination page". Another harness false positive: while the switch step's result card was up, the gremlin clicked the Elastic logo, went Home, and came back through the coach card. The step was judged as a pivot to Home. The gremlin now marks a step whose page the learner changed (`learnerLeft`), and the pivot check notes it. Audit pivots are judged as before. Tests: `scenario-recorder/test/session-judging.test.mjs` (both harness notes, and that they still fail without the learner). The episode passes on replay (`recordings/gremlin/g13-replay-before-after`), though the replay's timing didn't reach the note. (5) `discover-time-window`, guided, seed 71, expanded: the gremlin turned on the document panel's "Selected only" and reloaded (Kibana remembers the switch), so the document showed only the table's columns. The inspect step's Show me pins the status field and the route field, and the route field had no row: it failed twice. Fixed in shared code: `documentTable` turns "Selected only" off (`unifiedDocViewerShowOnlySelectedFieldsSwitch`, verified 9.5.2) when a field the step needs has no row, with the cursor in Show me and demonstrations ("Show every field, not only the selected ones."), with a plain click for a result card. Test: `doc-viewer-fields.test.mjs`. The episode passes on replay, the switch off and both fields pinned (`recordings/gremlin/g13-replay-selected-only`). (6) `deployment-version-regression`, demonstration, seed 71, expanded: the gremlin removed `url.path` (that run's drawn answer field) from the documents table. The next two cards spoke of the url.path column with nothing on screen to ring. Fixed in shared code: before a result card whose evidence names a column (`table_row` or `columns`), and again if the learner changes the view while it is up, the Discover adapter puts a missing column back where the run opened it (from the run's saved search), through `_a` (`missingColumns` and `restoreResult` in `adapters/discover.js`). The card reads "Putting the url.path column back, so the evidence is visible…". ES\|QL, and a page that never named its columns, are left alone. Checked first in 9.5.2: removing a column drops it from `_a.columns`, and header cells are `dataGridHeaderCell-<field>`. Tests: `discover-columns.test.mjs`. The episode passes on replay, the column put back once (`recordings/gremlin/g13-replay-deployment-s71-0`). (7) The same pack, episode 1: the coach asked for Try again on the window step, because the gremlin was typing into the date picker while the coach typed the window. That is the learner's doing, so the harness now notes a demonstration retry when a gremlin action used the step's own control in the 20 seconds before it (`sameControl` in `audit/session.mjs`, test in `session-judging.test.mjs`). Its replay then found a coach delay: the gremlin had hidden the field list, and after Continue the next step's card waited 8 seconds for its field and 3 more for the field list, so the coach showed nothing for 11 seconds. Fixed: a step on a field the field list hides points its opening card at what hides it (the hidden list's Show button, a field search with text in it, or a field type filter), which is the control the step starts with (`fieldListObstacle` in `adapters/discover.js`). The harness counts a coach button only when it is on screen (its click on an Advance hidden with the card waited out its timeout). The episode passes on replay, the next card 0.6 seconds after Continue (`recordings/gremlin/g13-replay-deployment-s71-1b`). (8) `rare-error-signature`, demonstration, seed 71, expanded: the gremlin hid the results (Panels visibility, `dscHideTableButton`). Verified 9.5.2 from the episode's page: Discover then draws neither the Documents nor the Field statistics tab, only `dscShowTableButton`. The Field statistics step waited for its tab at every Try again, for 10 minutes, and the demonstration never reached its debrief. Fixed in shared code: the Field statistics step shows the results first ("Show the results table."), a step on the results points its opening card at that button, and the documents steps show hidden results before reading which view they come back in, so results hidden on Field statistics are switched back to Documents too. Tests: two in `discover-filters.test.mjs`. The episode passes on replay (`recordings/gremlin/g13-replay-rare-s71-1`), but the replay's hide click missed, so a scripted check hid the results live: the Field statistics step showed them and reached its result, and with the results hidden again on Field statistics, the next step switched back to Documents and opened its document (`recordings/gremlin/g13-check-hidden-results`, with its script). (9) `log-pattern-noise-reduction`, demonstration, seed 71, expanded: the same hidden results, from the first step. The demonstration finished, but the two KQL cards that read the message column ringed nothing. Fixed in shared code: a result card whose evidence is in the results (`columns`, `table_row`, `field_cardinality`, `esql_row`, or an ES\|QL result target, the step's default focus included) shows them again before it is drawn, and again if the learner hides them while it is up (`resultsNeeded` and `restoreResult` in `adapters/discover.js`). The card reads "Showing the results table again, so the evidence is visible…". The hit count and the chart stay on screen with the results hidden (the window card passed in that episode). Test in `discover-filters.test.mjs`. The episode passes on replay (`recordings/gremlin/g13-replay-log-s71-1`). A scripted check hid the results in the first step: the warning card put them back, and all six result cards ringed their evidence on the way to the debrief (`log-hidden.mjs` and `log-output.txt` in `recordings/gremlin/g13-check-hidden-results`). **Done 2026-12-03.** The session ran 56 invocations (14 packs, seeds 41 and 71, both scopes, 2 episodes per mode) in about 5 hours, and 215 of 224 episodes passed. Each of the 9 that failed is one of the findings above, and each is fixed and passes on replay or in a scripted live check. The session reached the UI new since the last rounds: G-8's chart and G-9's routine alerts are on their packs' own routes, and in three seed 41 expanded episodes (`deployment-version-regression`, `discover-time-window`, `log-pattern-noise-reduction`) the gremlin pressed "Query in ES\|QL" and the coach took Discover back to the data view (G-12). Results: `recordings/gremlin/g13-s<seed>-<pack>-<scope>`, with the driver script, its results table and the invocation logs in `recordings/gremlin/g13-session`. Kibana Guide's `scenario-recorder/GREMLIN_TESTING_LEDGER.md` has a checkpoint for the session (2026-12-03): results by pack, the findings in brief, and lessons for the next session. The later fixes changed shared Discover code after the last Discover pack had run, so the final build was checked again: coach audit of the seven Discover packs and `esql-top-failing-routes`, demonstration and guided at 1440×900, 16/16 cases, 0 findings (`recordings/audit/g13-final-discover`), and the regression check for the hidden packs that share code, 10/10 cases, 0 findings (`recordings/audit/g13-final-hidden`). Python 260, node 208, protocol check. Committed by the user in `777dd0e` and published in rootfs `v15` (G-11, 2026-12-03) |
| G-14 | Seven fixes from the user's review of 2026-12-04, with `dashboard-panel-inspection` rebuilt as "the quiet panel" | Done | G-11 | Done 2026-12-04. Committed by the user in `3022f6e` (2026-12-04), and in every rootfs from `elk-guide-rootfs:v17` (`7a7ffed`). (1) Alert rule names in coach and briefing text are quoted (“…”), and the coach draws a quoted name as a monospace chip (`fillText` in `ui/coach-panel.js`, also used by the briefing). (2) "Triage an alert you're not familiar with" (title, brief, briefing). (3) The briefing reads "Preparing Kibana…" in its footer and on its button. (4) The drilldown's isolate goal card rings Failures by service (`goal_focus` panel_filter with panels only, a pill ringed only when a value is given). (5) An alert's View in Discover opened localhost: `server.publicBaseUrl` was fixed to `http://localhost:5601`, and Kibana writes `kibana.alert.url` from it. It is now unset, so alert links are paths (`/s/<space>/app/r?...`) on whatever origin the learner uses. The bootstrap pre-dismisses Kibana's "Configuration recommended" toast (`core.warnings.publicBaseUrlMissingDismissed`), and the alerts adapter rewrites a cross-origin Kibana link to the page's origin as a fallback. Checked live with a stand-in host (`lab.test`): the alert's link is a path, View in Discover opens on that host with the rule's filter and 40 failures, and no base URL toast shows. (6) The panel pack rebuilt (see the contract change log row of 2026-12-04): Failed requests counts only codes from 500 up (no title or description says so), Requests by status code shows every code, and customers get a drawn 4xx. Steps: time, click the code customers got most (Failed requests goes empty), Inspect Failed requests (`gte: 500`, ringed with its field through a new `request_line` option, `through`), answer. (7) APM's Comparison: Day before drew nothing, because a run's data reached only `BACKGROUND_SECONDS` back. An APM run now also gets its background traffic and its incident's transaction group one day earlier, every request healthy, in the APM streams only (`_day_before_requests`, `DAY_BEFORE_LEAD_SECONDS`), so no evidence count changes. Checked live on `trace-log-correlation`: the transaction page's Latency and Throughput draw a Day before line, and the day before has no failures. Then, at the user's request, today's normal traffic before the incident: an APM incident now reaches 20 minutes back (`APM_SIGNAL_WINDOW_SECONDS`), its first request at that start, with as many more requests as its longer window needs to keep the pack's rate (`_signal_shape`). So APM's opening view (the last 15 minutes) is the incident alone, opened at once or minutes later, and the cards' "every request" claims hold. Before it, the incident's transaction group runs normally at the same rate (`_group_requests`), through the rest of the pack's hour (seeded with the incident) and, with the background, hours back. Every request succeeds in an ordinary time, with the message "request completed", so no count of the incident's own requests changes. Checked live: over the last hour the group's throughput is steady and matches the day before, and its failed transaction rate goes from 0% to 100% at the onset. The last 15 minutes show only the incident. Coach audit of the four APM packs: see below. Checks: Python 265, node 201, protocol check, coach audit of the alert, drilldown and panel packs in demonstration and guided at 1440×900, 6/6 cases, 0 findings (`recordings/audit/item-fixes-2026-12-04`), and the panel demonstration again after the ring change, 1/1 (`recordings/audit/item-fixes-2026-12-04-ring`). Published from `v17`, see the start of this row |
| G-15 | The guided debrief recommends Kibana Quest by score | In progress | G-5 | **Implemented 2026-12-07:** the shared guided debrief (`.gd-quest` in `kibana-coach/src/ui/debrief.js`) suggests another guided run, in this scenario or another, at 80% or less. Above 80%, it recommends trying Kibana Quest. The tier label follows the same boundary, and the Quest link remains available at every score when `KIBANA_QUEST_URL` is set. No service, protocol, scenario file or launcher card changed. **Checks:** `guided-debrief.test.mjs` passes at 0%, 79%, 80% and 81%, with the link available at each score and the quest section hidden without a URL; `tests/test_plain_language.py` passes. **Remaining:** run the coach audit in guided mode at 1440×900 on one 3-step pack and one longer pack with `quest_link` passing. The `kibana-guide` Compose project was down on 2026-12-07, so this browser check has not run against this branch. The user publishes the rootfs, and its version is recorded here. Never run `iximiuz/publish-rootfs-image.sh` without the user’s go-ahead. **Score detail:** in 3- and 4-step packs, one hint can score above 80% but Show me cannot. In a 5-step pack, one Show me or two hints score exactly 80%, so the debrief suggests more practice. In 6- and 7-step packs, one Show me or two hints score above 80%. A link from one guide scenario to one quest incident remains out of scope. **Held back with G-5 (2026-12-09):** the quest section stays hidden in the published lab until the user says the quest is ready. The browser audits can still run locally with a stand-in `KIBANA_QUEST_URL`, which changes nothing in the published lab |

### Handoff notes for the next Kibana Guide agent

Written 2026-12-01, after G-1 and G-5. Updated 2026-12-02, after the shared groundwork and G-2, again after G-3 and G-4, and after G-7 with the user's decisions on the open questions, then after G-9 and G-10, and during G-12, when the user moved gremlin rounds to one session at the end (G-13), and after G-13 and G-11, when G-5's link was set (2026-12-03). Updated again on 2026-12-07, after the rename to Kibana Guide, with G-15 added, and on 2026-12-09, when the user held back the quest link. These notes are for whoever picks up this ledger next.

**Where things stand**

- **Everything up to G-13 is committed and published** in Kibana Guide: G-1 and G-5's setting (`ef25482`), the groundwork and G-2 to G-4 (`2841230`), G-6's rootfs bump (`47c998b`), G-7 (`a7c9e17`) and its rootfs bump (`4056dd3`), G-9 and G-10 (`f1b8b3b`), G-8, G-12 and G-13 (`777dd0e`). The published rootfs `v15` (`4f49652`) has everything up to `777dd0e`. Since then the user committed G-5's URL (`d7615ae`), G-14 (`3022f6e`) and more UI fixes, published `elk-guide-rootfs` `v16` to `v19`, then renamed the project (`b7f72a6`) and published `ghcr.io/lpmi-13/kibana-guide-rootfs:v1` on the new playground `kibana-guide-4b932cb4`. Check `git log` and `git status` first. Commit only when the user asks.
- **The local stack runs the latest code,** with the quest link off (`docker-compose.yml` defaults `KIBANA_QUEST_URL` to empty). Since 2026-12-09 the published lab's `start-lab.sh` leaves it empty too, until the user says the quest is ready.
- **Solo mode is gone, challenge mode isn't.** The challenge code (`request_diagnosis`, `score_session`, the answer form) stays for the hidden packs. The launcher no longer offers it. `coach-audit.mjs` and `gremlin.mjs` start a challenge through the API handoff when asked with `--mode challenge`, and default to demonstration and guided.
- **The launcher lists the 14 scenarios of the MVP:** the seven Discover packs, then the alert, drilldown, panel, two ES|QL and two APM packs (G-8 added the second ES|QL pack on 2026-12-02).
- **Last checks, 2026-12-02:** see the G-10 row for the four Discover packs it changed, the G-9 row for the alert pack, and the G-7 row for the rest. The two APM packs passed the coach audit (12/12), gremlin (32/32) and the live fault matrix, and a regression audit of the hidden APM packs and the four dashboard packs passed (12/12).
- **Last checks, 2026-12-03:** G-13's gremlin session over all 14 launcher packs, then the coach audit and the hidden-pack regression check on the final build. See the G-13 row.
- **If the user reports problems** from their QA of a published version, fix those before anything else.
- **Next steps, in order:**
  1. **G-8 to G-14:** done, committed and published (G-14 from `v17`).
  2. **G-5:** held back by the user on 2026-12-09 (see its row). Leave `KIBANA_QUEST_URL` empty in `start-lab.sh`, and add no other link to Kibana Quest, until the user says the quest is ready. Then set the URL, publish, and mark the row Done once the card and a guided debrief's link have been seen from the real `kibana-guide-4b932cb4` playground's Lab launcher pane.
  3. **G-15:** the score-based recommendation is implemented and its unit and copy checks pass. Run the two guided browser audits with a stand-in Quest URL set locally, then the user publishes the rootfs (see its row). Its quest section stays hidden in the published lab while G-5 is held back. Never run `iximiuz/publish-rootfs-image.sh` without the user's go-ahead.
  4. **After that, every Kibana Guide row is Done except G-5,** which waits for the user to say the quest is ready. What's left waits on the quest: the reworks below, if a quest incident needs their UI, and any contract change the quest agent proposes.
- **Settled by the user on 2026-12-02** (see Decisions): the panel pack rebuild stays, the contract change of 2026-12-02 is approved and applied to the field names table, and the other open questions became G-8 to G-10. G-8's teaching map row was approved on 2026-12-02. A new contract change still needs the user's approval.
- **Still open, for a later pass:** the reworks of `dashboard-incident-triage`, `retry-amplification` and `trace-error-propagation` wait until a quest incident needs their UI (see G-8).

**Shared groundwork: done 2026-12-02**

- **Launcher visibility.** The user decided that Kibana Guide's MVP now includes the six (see Decisions). So the `mvp` track means "the launcher lists it", and each of the six gets `"track": "mvp"` in `learning/catalog.json` when it meets the exposure checklist. No second track value is needed.
  - The tests that meant "the Discover log hunts" no longer read the track that way. `tests/test_prepared_runs.py` exempts launcher packs that write something shared (`WRITES_SHARED`, the alert pack). The challenge `CASES` in `tests/test_pack_rules.py` must cover every hidden pack, and may keep a visible pack's case. `tests/test_randomization.py` already lists the log hunts by id (`LOG_HUNT_PACKS`).
  - The other MVP-wide rules (guided prompts that don't name a field, background traffic either side of the incident) now apply to each pack as it is tagged. Both held for the alert pack without changes.
  - **Card order.** The six follow the seven Discover packs in the catalog, in the order of "Packs to expose": the alert pack first, as the way in.
- **Gremlin covers every surface** (checklist item 4). It explores the Kibana apps the scenario's own route visits: the app the pack opens in, plus Discover (and Kibana's `/app/r` redirect on the way) when one of its steps pivots there (`routeApps` in `scenario-recorder/gremlin.mjs`). Leaving those apps counts as navigation and is recovered as before. Tested in `scenario-recorder/test/gremlin.test.mjs`.
- **Alert rule ids are unique across Spaces.** Kibana keeps rules as "multiple-isolated" saved objects (verified 9.5.2: the same id in a second Space gets 409, then 404). The alert pack's fixed rule id therefore broke any run started while an earlier run's Space still existed (completed runs are kept 10 minutes): demonstration then guided practice got "Preparation did not complete". The pack now names its rule per run (`${run_id}`), and `create_alert_rule` in the controller accepts a 409 only when the rule is in the run's own Space. Tests: `AlertRuleTests` in `tests/test_surface_data.py`.
- **Two shared coach fixes that every pack with a pivot needs** (found by the alert pack's first audit, and needed by G-3's drill-down too):
  - A step that opens Discover through another page's link (an alert's View in Discover, a panel's Explore in Discover) gets no `result_state`. Before, the coach "put back" the earned search on arrival, which dropped the link's own filter: the alert's "Rule query DSL" filter, so Discover listed every event, not the rule's matches. `OPENS_LINKED_SEARCH` in `learning-service/server.py`, and `result_state` is optional in `protocol.d.ts`.
  - A guided last step that opens another page now shows its result card on that page before the debrief. Before, the leaving page took the service's `complete` and opened the debrief at once, and the result card never showed (`onComplete` in `kibana-coach/src/content-script.js`).
- **Prepare-ahead.** `active-alert-triage` is never prepared ahead, because its managed alert rule touches other runs. Its Start is slower than the others'.
- **Verification tools:**
  - **Coach audit.** `cd scenario-recorder && PW_CHANNEL=chrome node coach-audit.mjs --scenario <id> --mode demonstration --mode guided` runs both viewports at normal and Advance speed. A pack the launcher doesn't list starts through the API handoff.
  - **Gremlin.** `PW_CHANNEL=chrome node gremlin.mjs --scenario <id> --seed 41 --episodes 2 --actions 8`, and again with `--scope expanded`. Run rounds only in the final session (G-13), not after each row (the user's decision, 2026-12-02). Replaying an episode that already failed is fine at any time: it takes a minute or two.
  - **Live fault matrix.** `python tests/live_scenario_matrix.py --scenario <id> --replay` takes any pack, and it already declares distractors for these packs.
  - **Replay a failed gremlin episode** with `node gremlin.mjs --replay <episode dir> --out <dir>`, after a fix. Give each scope its own `--out`. Episode names are the same in baseline and expanded, so one scope's episodes overwrite the other's.
  - **One audit or gremlin run at a time.** They share the local Elasticsearch, Kibana and Chrome. A run that is stopped partway can leave its lab Space (`lab-<run id>`) and the alias `lab-run-<run id>`. Delete both if the controller no longer knows the run.
  - **Disk.** Elasticsearch's disk watermarks are 20 GB free (low), 10 GB (high) and 5 GB (flood stage). With about 11 GB free, runs failed to prepare ("timed out"), so keep well above 20 GB. Gremlin `trace.zip` files under `recordings/` are the usual cause, so delete old ones.
  - **Regression check for the hidden packs that share code:** `node coach-audit.mjs --scenario dashboard-incident-triage --scenario capacity-throughput-saturation --scenario esql-before-after-deploy --scenario esql-cross-service-summary --scenario trace-error-propagation --scenario retry-amplification --mode demonstration --mode guided --viewport 1440x900 --speed normal`.
- **Test commands:**
  - `python3 -m unittest discover -s tests` (257 tests on 2026-12-02, after G-10). `test_a_scenario_started_again_is_a_new_incident_in_every_value` fails now and then. Run it again before investigating.
  - `node --test kibana-coach/test/*.test.mjs scenario-recorder/test/*.test.mjs` (183 tests on 2026-12-02, after G-9. A bare directory argument fails on Node 22). `PW_CHANNEL=chrome` uses the installed Chrome for the browser tests.
  - After any protocol change, run `cd kibana-coach && npm run check:protocol`. It regenerates the samples and type-checks them strictly.
  - Deploy to the local stack with `docker compose up --build -d --wait scenario-controller learning-service kibana-gateway browser-telemetry`. The catalog and packs are baked into the controller and learning-service images.

**Coach fixes from the gremlin runs (2026-12-02)**

Five gremlin rounds on G-2 to G-4 (seeds 41 to 101) found these. Each failed episode passes on replay with the fixes. The coach's unit tests cover the dashboard return and search restore, the ES|QL fixes, the Inspector and the toast keep-out. Leaving edit mode, the panel's ⋮ menu, the cursor guard and the harness changes are checked only by the replays.

- **Leaving the run's dashboard.** A learner who opened the dashboard list (breadcrumb) or Home (logo) left a demonstration failing at every Try again. `kibana-bootstrap.js` now stores the run's first page as `home` in the `incident-coach:auto-connect` session config. The dashboard adapter's `returnHome` takes the learner back before a step (verified 9.5.2: a pushed `/app/dashboards#/view/<id>?_g=...` plus `popstate` returns in place, with no reload).
- **Dashboard edit mode.** In edit mode, Inspect moves into the panel's ⋮ menu, and the old fallback clicked Explore in Discover instead. The adapter now leaves edit mode first (a pushed `_a=(viewMode:view)`), and falls back to the panel's own ⋮ menu.
- **The dashboard's earned search.** A typed query (`status_code: 999`) or a one-minute window emptied every panel. `restoreSearch` puts back the earned window, no query and the step's `earned_filter` before the coach acts.
- **ES|QL.** The coach restores only the window in an ES|QL view (Show me after "Last 1 minute" ranked one route). A switch to ES|QL that finds Discover already in ES|QL mode completes, and the result card waits for the first ES|QL search. A step closes Discover's Inspector if a learner left it open, and an ES|QL result step shows a collapsed results table.
- **The coach card and the cursor.** The card keeps off Kibana's notices (toasts). The cursor never moves to a control that has left the page (it went to the top-left corner).
- **The harness** (`scenario-recorder/audit/session.mjs`, `harness.mjs`). It closes the coach's reopened briefing and any Kibana dialog before it presses a coach button, as a learner would. It doesn't fail a step the learner did themselves during a paused demonstration. It waits for a result card it advanced past early. `/internal/access_control/global_access/dashboard` answers 500 with security off, and is listed as a known silent failure.

**APM coach fixes from G-7's gremlin runs (2026-12-02).** The first round failed the same three ways in both APM packs: Show me after the learner opened APM's Settings or Add data, and an empty table or trace after the learner narrowed the window. APM keeps its search in the query string (`environment`, `rangeFrom`, `rangeTo`, `kuery`), so `kibana-bootstrap.js` now keeps the launch URL's query string in `home`.

- The APM adapter's `returnHome` takes each step back to its page (the Service inventory, the service's overview or the transaction's page), with the run's environment and window and no query, by a pushed URL and `popstate`. The exposed packs pass `service` and `transaction` in their steps' arguments, so a step finds its page from anywhere.
- A result card puts the run's APM window back if the learner changes it while the card is up (`resultDiffers` and `restoreResult`, through `KibanaAdapter.restoreResultView`).
- `KibanaAdapter.perform` acts once more, after `returnHome`, when a step's control went with the page (the learner clicked a link while the coach acted). This reaches the dashboard adapter too.
- The harness reads a result card the coach presents again as a new card (`result_card` events in `audit/harness.mjs`).
- Unit tests: `kibana-coach/test/apm-return.test.mjs` and the retry test in `restore-state.test.mjs`.

**These reach hidden packs.** The plan's scope rule first kept the shared code that hidden packs rely on unchanged too. The user relaxed that on 2026-12-02 (see Decisions). No hidden pack's files changed, but this shared code did:

- The APM adapter's changes (G-7) reach `trace-error-propagation` and `retry-amplification`. Their steps don't name a service or transaction, so `returnHome` uses the one on screen, or leaves the page as it is.
- The dashboard adapter's changes reach `dashboard-incident-triage` and `capacity-throughput-saturation`. Both also extend `templates/playbooks/dashboard.json`, so exposed-pack changes go in the packs' own `goal_overrides`, never in the template.
- The ES|QL changes reach `esql-before-after-deploy` and `esql-cross-service-summary`.
- The card, cursor, Inspector and `home` changes reach every pack. Each acts only in the situation it fixes (a toast, a detached control, an open Inspector, a learner off the dashboard).

Regression evidence, in demonstration and guided at 1440×900: the seven visible Discover packs pass the coach audit, 14/14 cases, 0 findings (`recordings/audit/v4-seven-original`). That run had every fix but the Inspector one, which acts only when an Inspector is open. The four hidden packs above pass with every fix, 8/8 cases, 0 findings (`recordings/audit/v5-hidden-shared`). **The user decided (2026-12-02) that these fixes stay:** how the shared code treats hidden packs doesn't matter, as long as the lab is fully playable.

**G-9 notes (2026-12-02)**

- **Kibana facts (9.5.2).** The Alerts page's Status control lists only active alerts unless the page opens with it cleared in `_a`. On a later history change the controls don't re-read `_a`, so the coach's `listAlert` clears them with their own buttons. The alert flyout has a pager (1 of 3) that moves between alerts, so every check reads the flyout's current title (`alertsFlyoutTitle`), and the details page's title (`alertDetailsPageTitle`) is the alert's rule. A row's More actions button sits in the expand column, and its menu (View rule details, View alert details) opens outside the row.
- **Drift notes in guided practice** reach the learner in the step's check-in card, when the step clock runs out. The guided debrief doesn't list them (a challenge debrief does). The live `action_result` carries only `outcome: drift`.
- **Seen, not changed:** on the Alerts table, when a step's target isn't on the page (the learner went back to the table during the inspect step), the coach card can sit over the rows' expand buttons. The learner can drag it aside. It was like this before G-9.
- **Harness.** A gremlin that leaves the scenario's pages mid-step can read the coach's "needs another attempt" before the runner records the navigation. The session now marks the retry as expected from the first reading off the route (`audit/session.mjs`).
- **The scripted wrong-alert check** is not in the repository. Its artifacts are under `recordings/audit/g9-wrong-alert`. The unit test `test_a_routine_alert_never_answers_the_page` in `tests/test_pack_rules.py` covers the same rules without a browser.

**G-10 notes (2026-12-02)**

- **How the timing works.** Each choice of a pack's `timing` gives `noticed`, `first` and `first_seconds`, counted back from the run's `created_at`. `first` is a plain moment, like the deployment pack's. Only `onset`, `rollout` and `noticed` set the coach's window, so it still starts at the five-minute mark before the noticed time. `choose_parameters` draws in order, and `timing` was added after the other parameters, so every existing draw, and with it each audit key's values, stays the same.
- **The controller flag** `signal_starts_at_oldest`, in a `seeded_events` profile, puts the last signal it seeds at the oldest bound of `signal_window_seconds`, after taking the draw. Packs without it are unchanged.
- **Seen, not changed:** the window always holds the first failure, but how much normal traffic comes before it depends on the clock: 0 to 5 minutes, and under 30 seconds in about 1 run in 10. In one live run the first failure fell exactly at the window's start. Changing this would change the shared window rule or the template's copy, which is outside G-10's scope.
- **Live fault matrix fixes** (`tests/live_scenario_matrix.py`, which nothing else imports). Each fixes something older than G-10:
  - `check_truth` skips an assertion with a `maximum`, such as "no successful request left". The service judges those only inside the learner's filtered view (`action_evidence`), so an unscoped run can never hold them. `http-error-regression` (`healthy_in_view`, `no_errors_in_view`) and `schema-drift-data-quality` (`with_route_in_view`) failed on this.
  - Another facet's evidence counts as a wrong answer only if its assertion matches at least as many records as the run's own (`assertion_count`). In the schema pack, the fields other than the answer spread over several values by design, so another facet's evidence also holds, on fewer records.
  - `DECLARED_DISTRACTORS` names `schema.route_present: false` for the schema pack, whose finding ("field: value") matches no single parameter value.
- **Disk.** Each gremlin episode's `trace.zip` was up to 1.6 GB, and about 27 GB was free after the rounds. G-12 has replayed its two episodes, and both pass, so the `g10-s*` traces can be deleted (about 3.6 GB).

**G-12 notes (2026-12-02)**

- **The two failing episodes, kept for replay** (give each its own `--out`):
  - `recordings/gremlin/g10-s41-http-error-regression-expanded/http-error-regression_demonstration_seed-41_episode-0`
  - `recordings/gremlin/g10-s41-log-pattern-noise-reduction-expanded/log-pattern-noise-reduction_demonstration_seed-41_episode-0`
- **What happens.** The gremlin's action 0 clicks "Query in ES\|QL" while the scope step runs. Discover's URL then has `_a=(dataSource:(type:esql),query:(esql:'FROM lab-run-<id>'))`. The scope step still completes. The next step (`filter_top_value` in the http pack, `enter_kql` in the log pack) fails, and so does every Try again for about 10 minutes, until the harness gives up (`recovery_failed`).
- **Why nothing recovers it.** Before a demonstrated step (or a guided Show me), `content-script.js` compares the view with the step's `restore_state` (`searchDiffersFrom`) and puts the search back (`restoreSearch`). In an ES\|QL view both deliberately compare and restore only the window, because the ES\|QL pack's own route is in ES\|QL. `restore_state` (`restore_state` in `learning-service/server.py`) doesn't say which language the step expects. `KibanaAdapter.perform` (`kibana-adapter.js`, near line 376) calls each application adapter's `returnHome` before a step, but the Discover adapter (`adapters/discover.js`) has none.
- **Suggested fix.** Know which language the step expects. Either `restore_state` carries it, replayed from the completed goals (a `switch_query_language` or `enter_esql` goal makes it ES\|QL), which is a protocol change (`protocol.d.ts`, then `npm run check:protocol`). Or the coach decides from the command type. When Discover is in ES\|QL mode and the step expects the data view, go back to the run's data view, keep the window, and put the earned query and filters back (`restoreDiscoverState`). The run's first page is in session storage as `home` (`incident-coach:auto-connect`, written by `kibana-bootstrap.js`). Find out in 9.5.2 how Discover leaves ES\|QL mode reliably: a pushed URL to the home's `#/view/<saved search id>` plus `popstate`, as the dashboard adapter's `returnHome` does, or Discover's own control. Check whether it asks to confirm dropping the ES\|QL query. Tell the learner on the card, as the Inspector fix does.
- **Guided practice** probably has the same gap, since Show me takes the same path. The observer already reports the switch (`query_language_changed`). None of G-10's guided episodes clicked the button. It had the gap, and G-12's fix covers it: the row's scripted check presses Show me after a switch to ES\|QL.
- **Verify:** both replays pass. Add a unit test for the new path. Run the coach audit for the seven Discover packs and `esql-top-failing-routes`, demonstration and guided at 1440×900. Run the regression check for the hidden packs, since the two hidden ES\|QL packs share this code. The gremlin round on the Discover packs (seed 41 in the expanded scope, which reaches the button first) moved to G-13.
- **How Discover goes back (verified 9.5.2).** An `_a` that names the run's data view, written to Discover's URL, switches it back in place with no dialog. Without `columns` Discover shows each document's `_source`, so the coach sends the run's opening columns and sort. Pushing the run's own page (`#/view/<id>`) leaves ES\|QL as it is: the tab keeps its state. "Switch to Classic", in Discover's top bar, asks to discard the query ("Discard and switch", with "Don't ask me again"), then opens an ad hoc data view without the run's columns. So `openingDataView` in `adapters/discover.js` reads the run's saved search (`/api/saved_objects/search/<id>`: the data view in its references, columns and sort in its first tab), lays the opening page's own `_a` columns over them, and without a saved search uses the Space's `lab-<run id>` data view.
- **Why not a Discover `returnHome`.** `KibanaAdapter.perform` retries a step through its surface's `returnHome` when a control goes with the page and the URL changed. On Discover the URL changes with almost every action, so every failing Discover step would wait another 20 seconds before failing. The content script's search check covers the goal card, Show me, Try again and the result card instead. A switch to ES\|QL in the middle of the coach's own action fails that attempt, and Try again or Show me recovers it.
- **Seen, not changed:** a restored pill uses the earned field name (`user_agent.name`), not the `.keyword` twin that Top values used. Every search restore does this, and the service treats the two as one field.
- **Seen, not changed, for the user to decide:** the mirror case in the ES\|QL packs. A learner who selects "Switch to Classic" (and Discard and switch) before the `enter_esql` step leaves Discover without its ES\|QL editor, so the step can't find `kibana.esql_editor` and fails at every Try again. The same goes for the reading step after it. `restore_state.language` now says `esql` for those steps, so the coach could switch back (`runEsql`), but the reading step also needs the earned ES\|QL query, which `restore_state` doesn't carry. G-12's row scoped this out ("a step of a pack whose own route has switched to ES\|QL is left in ES\|QL"). No gremlin round has clicked it yet.

**G-8 notes (2026-12-02)**

- **Kibana facts (9.5.2).** An ES\|QL result with a date column from `BUCKET` and one text column draws a bar chart in Discover's chart area, one series per text value, with a legend (`legend-<value>`). Each extra numeric column adds a series per value, so the pack's query keeps one measure. With two `BY` columns the results are a plain grid (`euiDataGridRow`, with `[role='row'][data-grid-row-index]`), not the cascade that one `BY` column gives. A query without `LIMIT` shows "No limit defined, adding default limit of [1000]" as a warning under the editor.
- **Not checked:** whether the chart stacks its series. It doesn't matter here, because the old release's rate is 0. A pack that charts two rates that aren't 0 should check it, since stacked rates would add up.
- **Traffic after the run is created.** Companions with negative offsets keep both releases serving for 15 minutes after `created_at`. They have no jitter, because the controller turns a jittered offset below 5 seconds into 5 seconds ago. The background requests already do this for the other services.
- **`timing` and incident moments.** Every number in `timing` whose name doesn't end in `_seconds` becomes an incident moment (`incident_moments`), so the companions' counts sit in a nested `timing.counts`.
- **Seen, not changed:** the briefing lists the noticed time before the rollout time. The deployment pack does the same (shared briefing layout).
- **Disk.** About 24 GB was free after these runs. The two `g10-s41` traces (3.8 GB) can go, because their replays need only `actions.json`. The session wasn't allowed to delete them, so that is the user's call.

**What a first pass found in the six packs**

This list isn't exhaustive. Each pack still needs a full read against the exposure checklist, the user's investigation process rules (baseline before "background noise", start from the failures, exact quantifiers, nothing claimed before it is on screen, an explicit reason for the first field, the debrief as a short "We…" story) and the copy rules.

- **All six:**
  - The briefing has `noticed_at`, so it shows a clock time with "N minutes ago". No pack has `timing` or `timed_facts`.
  - 12 seeds give 4 to 10 distinct parameter sets.
  - The routes are as listed under "UI routes of the candidate packs".
  - Their guided and demonstration copy is the shared template's, and generic. Examples: "the value that stands out" and "whose latency or failures stand out". The rule asks for an explicit reason for the first choice.
- **`active-alert-triage` (G-2):** done, see its ledger row. Still open, not required by the checklist: the run has one alert and no routine ones, while the quest's page arrives "among routine ones". A second, routine rule (noise that fires, or one that has recovered) would make the first step a real choice and make its drift note reachable. The user decided to build it (G-9).
- **`dashboard-panel-inspection` and `dashboard-drilldown-to-evidence` (G-3), seen while doing G-2.** All the G-3 and G-4 points below are done (2026-12-02, see the rows):
  - The panel pack's isolate evidence states what its Inspect step only shows later ("That series counts transactions only"), which breaks "nothing claimed before it is on screen".
  - Its inspect step is titled "Check the records behind the chart" though it opens Inspect, and a hint reads "Failed payment transactions's request".
  - Both packs' isolate steps pick "the value that stands out" with no reason for the choice.
- **`dashboard-drilldown-to-evidence` (G-3):**
  - The evidence copy reads "is a orders request" (wrong article).
  - The scope step's demonstration has no reasoning.
- **`dashboard-panel-inspection` (G-3):** its isolate evidence has a semicolon ("counts transactions only; the other panel…"). The plain-language lint doesn't catch semicolons in pack copy.
- **`esql-top-failing-routes` (G-4), done:**
  - Its skills list `calculated-fields`, but the query has no `EVAL` (checklist item 7).
  - Its briefing says counts can hide a smaller route that fails more often, yet the query only sorts by failures.
  - Adding `EVAL` for the failure rate fits both, and the quest's rate-against-count decoy.
- **`trace-log-correlation` (G-7), done:** its skills listed `time-context` and `document-details`, but its route ends on the trace's Logs tab without opening a log document. The two skills were dropped.
- **`slow-dependency-trace` (G-7), done:** the generic template copy was rewritten (see the row).

## Ledger: Kibana Quest

Agent works in `/home/adam/projects/kibana-quest`. Status as of 2026-12-07, brought in line with the quest's own `LEDGER.md` (checked there on 2026-12-03 and 2026-12-04). That file has the full evidence for each row: session ids, measurements and screenshots. Every incident below is in the public `v5`. On 2026-12-09 the user decided the quest isn't ready for learners yet: neither project links to the other until they say it is (see Decisions). The guide's link is hidden, and the quest adds no link to the guide.

| ID | Work | Status | Depends on | Done when |
| --- | --- | --- | --- | --- |
| Q-1 | Project skeleton: copy the shop, synthetic customers, VM image build, publish script and real-VM harness from Break Team, trimmed to one player | Done | — | `make test` passes. There are no imports from, or edits to, Break Team or Kibana Guide. **Done:** `make test` passes, with no imports from Break Team or Kibana Guide (`00e1f61`). |
| Q-2 | Platform checks, as listed in Part 1 | Partial | Stock VMs, or Q-1's images | Results recorded in `docs/spike-results.md`, with a proposed resource budget and tier. **Partial:** `docs/spike-results.md` proposes 10 vCPU and 15.5 GiB on a paid tier, from paid runs and two free-tier runs of `v5`. Left: whether a background Terminal or IDE tab keeps a free-tier session alive through a full repair, Kibana's rendered latency through its Labs tab, an anonymous `noSSH` attempt, and HTTP Git (the quest uses `git://`, so decide whether to add smart HTTP or record the deviation). Keep the paid tier until a full free-tier repair survives the idle rule. |
| Q-3 | Five-VM substrate: k3s on `app-01` and `app-02`; Postgres on `data-01` (`noSSH`); Elasticsearch, Kibana, the load balancer and synthetic customers on `ops-01` (`noSSH`); the workstation on `desk-01` | Done | Q-1 | A healthy shop with real traffic on a real playground, with the tabs from Part 1. **Done:** a clean pinned session booted all five VMs, both k3s nodes and every shop pod with no live patches, and the user saw the Incident, Kibana, Terminal and IDE tabs render. |
| Q-4 | Logs in Kibana: the shipper, ingest pipelines, contract field names, Postgres logs with lock waits and application names, and two hours of backfill that continues into live data without a gap | Done | Q-3 | Discover shows the contract fields for every service. A test checks the contract fields. Backfilled and live documents have the same fields. **Done:** `e2e/telemetry.py` passed on a clean pinned session: the contract fields for all seven services, 121 backfilled minutes with no gap, and live documents with the same fields. |
| Q-5 | Platform repo, git server, reconciler and bot commits | Done | Q-3 | A push from `desk-01` reaches the cluster and the load balancer within about 10 seconds. Manual changes to managed objects are put back. Each apply is logged with its commit id and shows in Kibana. **Done:** a push from `desk-01` reached the load balancer in 0.9 seconds and the cluster in 1.9. The reconciler put back a manual change in 21.7 seconds, and its applies show in Discover with their commit ids (`e2e/platform.py`). |
| Q-6 | Kibana content: data view, overview dashboard with the trap panel, SLO alert and routine alerts, all following the contract | Done | Q-4 | Saved objects are generated from code, and the alerts fire and recover on real data. **Done:** saved objects from `tools/generate_saved_objects.py`, with the 4xx and 5xx trap panel. The customer-facing and routine alerts fired and recovered on real traffic. |
| Q-7 | Controller and evaluator: choose and seed, inject, confirm, page, clock, stability window, side-effect checks, give up | Done | Q-3, Q-5 | Missing evidence counts as failure. The clock stops and resumes as specified. Tested with a stub incident on real VMs. **Done:** `e2e/stub.py` on real VMs: unknown evidence kept the page Active, a pass froze the clock, a fail resumed it, and a second pass resolved after the 120-second stability window. |
| Q-8 | Incident page: preparing (with Kibana cache warming), page, clock, status, give up, reveal | Done | Q-7 | Works in the playground's Incident tab, and its copy passes the plain-language lint. **Done:** preparing, the page, the clock, Give up and the reveal, checked in Chrome on real VMs, and the user saw the Incident tab in iximiuz Labs. |
| Q-9 | Runbooks and their README, in the IDE tab | Done | Q-5 | They open in the IDE tab, follow the runbook rules and pass the lint. **Done:** the runbooks open in the IDE tab on a real VM and pass the lint. |
| Q-10 | Incident: a bad release with a decoy | Done | Q-5, Q-7. Release gated on G-6 | It meets the incident checklist. **Done:** on real VMs, reverting only the bad commit resolved the page, and reverting both releases left it Active. |
| Q-11 | Incident: one client overloading orders | Done | Q-6, Q-7. Release gated on G-6 | It meets the incident checklist. **Done:** on real VMs, blocking the busiest client (the decoy) left the page Active, and blocking the drawn client resolved it. |
| Q-12 | Incident: a forgotten session holding a lock | Done | Q-4, Q-7. Release gated on G-6 | It meets the incident checklist. **Done:** on real VMs, ending the drawn blocking session resolved the page. Ending the backup session, the plausible wrong fix, failed the evaluator. |
| Q-13 | Publish the playground | Done | Q-8, Q-9, and at least one of Q-10 to Q-12 that has cleared its gate | Published with pinned digests. The playground URL is recorded in the contract's links, which unblocks G-5. **Done:** public at `kibana-quest-6f3e22af` (see Links). `v1` on 2026-12-02, now `v5` with five pinned digests (`playground/v5.yaml`). |
| Q-14 | Traces: OpenTelemetry in the shop, a collector or APM Server, and the APM UI verified in 9.5.2 | Done | Q-4 | Services, waterfalls and errors render in the APM UI from real traffic. **Done:** the 9.5.2 APM UI rendered all four services, a failing waterfall and grouped errors from real traffic. Public since `v2`. |
| Q-15 | Slice 2 incidents: slow query, retries, error deep in the chain | Done | Q-14. Release gated on G-7 | Each meets the incident checklist. **Done:** each incident passed an intended and a wrong fix on real VMs: the deep error (`v3`), the slow query (`v4`) and retries (`v5`). |
| Q-16 | Later incidents that need only logs: a job running too often, and a route sent to the wrong upstream | Deferred | Q-7. Release gated on G-6 | Each meets the incident checklist |
| Q-17 | Match the reveal's guide titles to the launcher | Planned | The contract change of 2026-12-07 (titles) | `GUIDE_WAY_IN` and `GUIDE_CLIENT` in `services/quest/quest/catalog.py` use the teaching map's titles: "Triage an alert you're not familiar with" and "Inspect a panel that looks normal". A test pins every title the reveal can name to the teaching map. The fix is in a published quest version (`v6`), recorded in this row |

## Where the projects meet

Most work runs in parallel. The projects meet at four points:

1. **Contract changes.** Either agent may propose one, and the user approves it.
2. **Gate for slice 1.** G-6 (a guide version with the alert, dashboard and ES|QL packs) must be published before Q-13 can include any slice 1 incident.
3. **The quest link.** Q-13 (the quest's first publish) gives G-5 the URL for its link. Since 2026-12-09 the link also waits for the user to say the quest is ready.
4. **Gate for slice 2.** G-7 (the APM packs published) must be done before slice 2 incidents ship.

G-1 and Q-1 to Q-2 can start immediately.

## Decisions to leave open

- **Tier.** Free tier or paid only.
- **Stability window.** Its length, which affects how the 30 minutes feel.
- **Live status during the incident.** Should the incident page show the customer status ("Customers affected", "Checking that the fix holds", "Resolved")? Or should it show only "Resolved", leaving the learner to confirm recovery in Kibana as they would on a real shift?
- **The reveal.** How much it shows after the end.
- **Reworks.** Which of the four packs under "Packs that could qualify with a rework" are worth reworking (G-8). `esql-before-after-deploy` has the strongest case, because the bad-release incident is a change over time.
- **Names.** Settled: `kibana-quest-6f3e22af` for the quest, and since 2026-12-07 `kibana-guide-4b932cb4` for the guide (see Links).
