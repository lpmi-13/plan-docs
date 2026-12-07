# Feature Map Lab: iximiuz tutorial plan

**Status (2026-12-07).** Started. The design is still being discussed, and this plan is not yet ready to build from. Rows marked *decided* in §2 came from the user. Rows marked *proposed* are awaiting confirmation. §10 lists what to settle first.

The lab teaches the process in [FE_BE_APPLICATION_FEATURE_MAP.md](FE_BE_APPLICATION_FEATURE_MAP.md) (the guide). The guide stays the real-world reference and the lab's answer key. Its Taskboard examples are the lab app's, and its §5.4 describes the app's CLI that the lab ships. The lab teaches a smaller version of the guide's process. Its format follows the [15 million web servers tutorial](../15million/tutorials/15-million-web-servers-on-one-vm/index.md): the text shows code and commands with their real output, the learner writes every file, and tasks check the results.

---

## 1. What the learner experiences

The learner is an engineer who has never built a feature map. They start with a working React and Django app in a Gitea repository, ordinary CI, and nothing map-shaped. They finish with a partial map:

- two journeys mapped and proved by tests, with everything else listed as pending;
- four rules they wrote themselves, running in CI;
- one critical user journey (CUJ) with an SLO that CI keeps in step with the code.

Along the way they see CI fail and pass because of the map, on pull requests from a teammate.

By the end, they can:

- say why the map lists journeys rather than endpoints, and why endpoints are a journey's entry points and dependencies;
- produce an inventory from the code, and explain why memory is not a source of truth;
- write a journey file, and an executable journey test that leaves proof behind;
- turn the map into a CI gate with a rule, and see it catch a real change;
- explain why a partial map is useful in CI as soon as the ratchet exists;
- use the map's data to choose a CUJ, and keep its SLO covering what the journey really depends on.

No LLM agent runs anywhere in the required path. The closing step shows what an agent would be handed (the map, the app's CLI, and a short skill file) as text, and running one is optional.

## 2. Decisions

| Decision | Status |
| --- | --- |
| Learners start with nothing that approximates a feature map: no unfinished rules, no stubs, and no pre-built map tools. They create every rule entirely themselves. | decided |
| The lab is a tutorial (`kind: tutorial`), following the 15million approach. | decided |
| The app's own CLI, `taskboard` (guide §5.4), comes pre-built as part of the app. It stays map-agnostic, and each action prints its Playwright line. | decided |
| No LLM agents in the required path. | decided |
| Keep the secondary goal: the map informs the choice of CUJs and keeps their SLOs honest. | decided |
| Pre-built is what any app repository has before anyone thinks about a map. Everything whose only purpose is the map, the learner writes (§3). | proposed |
| Four rules replace the guide's full set of checks (§4). | proposed |
| A teammate bot account opens pull requests that carry the faults (§6). | proposed |
| A fixed seven-day traffic file stands in for production metrics (§5, step 8). | proposed |
| Rules are TypeScript files that Node 26 runs directly, type-checked with `tsc` in CI. | proposed |
| Show one, then you do one: the tutorial walks through the first journey file and test in full, and the learner writes the second journey alone. | proposed |
| One playground with one VM, in keeping with the one-playground rule. | proposed |
| The lab's Taskboard sends no email, so the stack has no Mailpit. | proposed |

## 3. What is pre-built, and what the learner writes

| Pre-built | Learner writes |
| --- | --- |
| **Taskboard:** a React and TypeScript frontend, and a Django and DRF backend with a committed `uv.lock`. The route patterns already live in `frontend/src/routes/paths.json` and the router reads them (the guide's first refactor, done ahead of time). Every page has a `main` landmark and accessible names. | **Inventory:** the `feature_inventory` command that lists every endpoint by the ID Django itself uses, and the step that reads `paths.json` |
| `compose.yaml`, which runs a fresh copy of the app under any project name and port, and a seed command for `alice`, `bob`, `mallory`, and the "Seed project" | **Map files:** journey files, `ignore.yaml` with a reason per entry, and `pending.yaml` |
| Ordinary CI in `.gitea/workflows/ci.yaml`: lint and unit tests | **The route-labelling middleware** that adds `X-Route` |
| `taskboard`, the app's CLI (guide §5.4) | **Journey tests:** the Playwright config, fixtures (proof, read-back, observed calls), the read-back command, and the journey tests |
| Gitea, with the repository, a `learner` account, and a `teammate` bot account, plus a runner | **Four rules** (§4), and the CI workflow that runs them |
| Node 26, uv, Docker, Playwright, and Chromium, with warm caches | **CUJ work:** the fan-in report, the CUJ marking, and the SLO file |

The middleware is the closest call. It changes app code, but it exists only so the map's IDs appear on responses, so it is the learner's.

## 4. The four rules

Each rule is a TypeScript file in `verification/rules/` that reads files and prints a verdict. No rule starts the app. CI produces the inputs (the inventory, the test list, and the test results), so every rule is fast and gives the same answer every time. CI runs each rule as its own named step, so a failed run names the rule. Each failure message names the item and the fix, as in the guide's §6.3 example.

| Rule | Fails when | Reads | Guide equivalent | Arrives in step |
| --- | --- | --- | --- | --- |
| **1. Coverage ratchet** | An endpoint or page is in no journey, not ignored, and not pending, or `pending.yaml` gained an entry | the inventory, `paths.json`, journey files, `ignore.yaml`, `pending.yaml` on this branch and on the base branch | `check` rules 3, 4, 6 | 4 |
| **2. Tests match the map** | A sub-feature has no tagged test, or a test's tag names no sub-feature | journey files, `playwright test --list --reporter=json` | `check` rule 8 | 6 |
| **3. Observed equals declared** | A journey's tests called an endpoint its file doesn't declare, or never called one it does | journey files, test results with `observed.json` attachments | `check-run` rule 3 | 7 |
| **4. CUJ coverage** | A tier-1 journey has no SLO file, or its SLO misses an endpoint the journey depends on without excluding it for a reason | journey files, `slos/` | `slo-check` | 8 |

Rules 1, 2, and 4 run in a static job. Rule 3 runs after the journeys job. The guide's other checks are left out, and the closing step names them as where to go next: schema validation, unique IDs, dead references, evidence, entry pages visited, direct API calls, the inventory self-check, and the generated index.

## 5. The learner's path

Each rule arrives right after the learner hits the problem it solves. The times are estimates that haven't been tested yet.

| Step | The learner | What they see | Time |
| --- | --- | --- | ---: |
| **1. Meet Taskboard** | Signs in as `bob` with `taskboard sign-in bob`, looks around with `snapshot` and `aria-click` and in the app's tab, and writes down in plain words what a user can do | Their first map, in prose. Each `taskboard` action also prints the calls it made and its Playwright line. | 10 min |
| **2. Inventory** | Writes `feature_inventory`, and reads `paths.json` | The inventory has things the look-around missed: a delete endpoint nothing calls, a legacy CSV export, the admin, and health checks. The code is the source of truth, not memory. | 15 min |
| **3. First journey file** | Writes `create-task.md` in full, with the tutorial: entry points, dependencies read from the frontend and seen with `taskboard`, and happy, failure, and permission sub-features | A journey groups endpoints and pages around what a user sets out to do | 15 min |
| **4. Rule 1, and the first CI run** | Writes the coverage rule. Its first run lists every unmapped item. They sort that list into `ignore.yaml`, with reasons, and `pending.yaml`, add the rule to CI, and push. | Green on main. Then teammate pull request 1 goes red with "new API surface is not on the map", and they map the endpoint on the pull request's branch. A partial map is useful in CI as soon as the ratchet exists. | 25 min |
| **5. Executable journeys** | Writes the Playwright config and fixtures (proof, read-back, and `uniqueName`) and the `create-task` test, drafted by walking the journey with `taskboard` and pasting its code lines. Runs the test locally and opens the report. Then maps and tests `assign-task` alone. | Video, trace, screenshots, and a read-back of the stored row, for every sub-feature | 35 min |
| **6. Rule 2, and journeys in CI** | Writes the tests-match rule, and adds a CI job that starts a throwaway stack and runs the journeys | Teammate pull request 2 renames a button and deletes the test that broke. Rule 2 names the sub-feature with no test. They restore the test with the new name. | 15 min |
| **7. Rule 3, the turning point** | Writes the `X-Route` middleware, records each test's calls in the fixtures, and writes the observed-equals-declared rule | The first run fails on their own map: a dependency that appears only on a path they never clicked. Turning on `taskboard --show-header X-Route` makes calls print as map IDs. Then teammate pull request 3 adds a fetch, and rule 3 names it as called but not declared. | 35 min |
| **8. CUJs** | Writes a short report: fan-in per endpoint, joined with `ops/traffic-7d.json`. Scores the journeys with the guide's sheet (Appendix D.4), marks one tier-1 CUJ, writes its SLO file, and writes rule 4. | The busiest unmapped endpoints show which pending entry to map next. Teammate pull request 4 adds a dependency to the CUJ: rule 3 fails until it is declared, then rule 4 fails until the SLO covers it. | 30 min |
| **9. Wrap-up** | Reads the pending count, the guide's other checks, and what an agent would be handed | Where the map goes next, without an agent having to run | 5 min |

The total is about three hours.

The traffic file has the shape of a production metrics export, keyed by `http_route` and `http_request_method` as OpenTelemetry records them. The learner joins it to their map IDs, which shows the guide's point that the map's IDs match production metrics with no translation (guide §10.4).

Taskboard is built to make these moments happen:

- The inventory surprises in step 2 exist in the backend.
- One of `create-task`'s dependencies is called only on the outsider's path, which looking around as `bob` doesn't reach but the permission sub-feature does.
- The traffic file makes `create-task` the clear top choice in step 8, so teammate pull request 4 lands on the journey the learner marks as tier 1.

## 6. Teammate pull requests

| Pull request | App change | Rule that fails | The learner's fix | Lesson |
| --- | --- | --- | --- | --- |
| **1. Show a task count** | New `GET api/projects/<int:project_id>/tasks/count/`, called by the task list | 1 | Add it to `create-task`'s `depends_on` | The ratchet stops a partial map from falling behind |
| **2. Rename "Create task" to "Add task"** | Renames the button; the teammate deleted the test that broke | 2 | Restore the test with the new name, and update the journey's `how` line | Never weaken a journey; accessible names are shared vocabulary |
| **3. Show labels on tasks** | The task list also fetches `GET api/projects/<int:project_id>/labels/` | 3 | Declare it in every journey whose tests load that page | The map is checked against what the app really does |
| **4. Suggest similar tasks** | The new-task form fetches `GET api/projects/<int:project_id>/tasks/similar/` | 3, then 4 | Declare it, then cover it in the SLO or exclude it with a reason | A frontend change becomes a reliability decision, mechanically |

The `teammate` bot opens each pull request when the tutorial reaches its step: a task does it, chained with `needs:` to the previous step's completion. The bot branches from main at that moment, so the pull request's CI runs the learner's current rules. Pull requests contain only app changes. The learner fixes each one by pushing to its branch, sees CI go green, and merges it.

## 7. Grading

The tutorial fixes the interfaces, and the learner writes the code behind them:

- file names and locations;
- the commands CI runs;
- exit codes (0 passes, 1 fails);
- failure output that names each offending item by its map ID.

Graders then test behavior, not code, so any correct rule passes:

- **Local checks.** A grader checks out a ref into a temporary worktree and runs the learner's own commands twice. On the clean tree it requires a pass. With a prepared fault applied as a patch, it requires a failure that names the fault. The faults are the teammate changes, so a rule that always fails, or fails for the wrong reason, can't pass.
- **CI checks.** A grader reads Gitea's API for the pull request's head commit: first a failure in the expected step or job, then success. These are two tasks chained with `needs:`. Tasks never go back once completed, so "saw red" stays complete after the pull request turns green.
- **Hints.** As in 15million, every grader prints one line when it fails and writes it to a hint file for the task's `hintcheck:`.
- **The finish line.** Main's latest run is green with all four rules, and the pull requests are merged.

The graders and the bot helper are lab machinery, written in Go and compiled into the image. Breaking things on a scratch branch, as in the guide's "it can fail" lists, is suggested as an optional exercise and isn't graded.

## 8. Playground and system design

```text
dev-01 (one VM)
  Gitea 28 (SQLite)          repository taskboard; accounts learner and teammate (bot)
  Gitea runner, host mode    jobs share the VM's Docker, npm and uv caches, and Playwright's browsers
  Docker                     the learner's stack (project "learner", port 8080)
                             a throwaway stack per CI run (project and port from the run ID)
  Chromium                   the taskboard CLI's browser, and Playwright test runs
  graders and bot helper     Go, run by the examiner's tasks
```

| Tab | Shows |
| --- | --- |
| Terminal | The learner's shell, with the repository cloned and Git credentials set |
| Gitea | Pull requests, CI runs, and logs |
| Taskboard | The learner's stack |
| Screens | `taskboard`'s numbered screenshots, so learners see what the headless browser sees |
| Report | The latest local Playwright report, and the evidence from CI runs |

- **Host-mode runner.** CI runs download nothing, and a one-learner playground needs no job isolation. The app's images and BuildKit cache are built into the rootfs, so a CI build rebuilds only the layers a change touches.
- **Gitea settings from earlier labs:** `[security] X_FRAME_OPTIONS = unset` for the tab, and the default `PUBLIC_URL_DETECTION = auto`. Gitea 28 has native bot accounts.
- **Evidence.** Gitea's support for `actions/upload-artifact` is a spike item. The fallback is for the host-mode job to copy the Playwright report into the folder the Report tab serves, one directory per run.
- **Proposed size:** 4 vCPU, 8 GiB RAM, and 20 GiB of disk, to be measured. The peak is two app stacks, two Chromium processes, Gitea, the runner, and an image build at once.
- **Languages:**
  - TypeScript for the frontend, the CLI, the rules, and the tests;
  - Python with Django, as a uv project, for the inventory, middleware, and read-back;
  - Go for the lab's machinery.

## 9. Versions

The rule is the newest LTS line where a project has one, and otherwise the latest stable release. Everything else follows the guide's Appendix C, read on 2026-12-06: Django 5.2.20 LTS, DRF 3.18.3, Python 3.14.10, PostgreSQL 18.7, Playwright 1.65.2, TypeScript 7.0.2, uv 0.13.13, Docker Engine 29.10.1, Compose 5.8.1, and Caddy 2.11.9. The lab adds:

| Component | Version | Note |
| --- | --- | --- |
| Gitea | 28.4.0 | Released 2026-11-15; no LTS line |
| Gitea runner | v6.2.0 | Released 2026-12-05, from `gitea/runner` on gitea.com |
| Rootfs base | `ghcr.io/iximiuz/labs/rootfs:ubuntu-26-04` | Ubuntu 26.04 LTS. It is public (checked 2026-12-07); 15million used `ubuntu-24-04` |
| Node.js | 26.14.0 LTS | On 2026-12-07, `node rule.ts` ran a typed rule directly in `node:26-slim`, with no flags or warnings |

## 10. Questions to settle

**For the user:**

1. **Session length.** The path takes about three hours. If a free-tier session still ends at 60 minutes, one tutorial won't fit. A course whose lessons start from a reference checkpoint would replace the learner's own earlier work, which cuts against learners creating everything. The free-tier limits changed around 2026-11-25, and `--as-free-tier-user` no longer reflects them. Measuring a real free-tier session's play and idle limits needs the user's help.
2. **The proposed rows in §2.**

**For the first spikes:**

1. **Gitea Actions on pull requests:**
   - which workflow file runs for a pull request from a branch in the same repository;
   - what the API exposes about a failed run: job statuses, step results, logs;
   - whether to fetch actions from GitHub at run time, mirror them into Gitea (`DEFAULT_ACTIONS_URL = self`), or avoid them in host mode;
   - whether `upload-artifact` works.
2. **Frames:** whether Taskboard's Django session and CSRF cookies, and Gitea, work inside the platform's tabs. If not, use `target: window`.
3. **CI duration** with warm caches. The aim is a journeys job of three minutes or less, so the red and green loop stays tight.
4. **Memory and CPU peaks** on the proposed VM.

## 11. Build sequence

| Stage | Build | Done when |
| --- | --- | --- |
| **0. Spikes** | The questions in §10, on a stock playground with Gitea, the runner, and a stand-in app | Each question has a measured answer, or a chosen fallback |
| **1. App and answer key** | Taskboard with its built-in surprises, `taskboard`, the reference solution (the guide's examples plus the four rules), and the four teammate branches | The whole path runs locally from an empty map to green main, and each teammate change turns the expected rule red |
| **2. Playground** | Rootfs, manifest, Gitea and runner setup, graders, the bot helper, and a walkthrough script like 15million's `harness/tutorial_walkthrough.sh` | A fresh playground passes the walkthrough with every task going from red to green |
| **3. Tutorial** | The text, with real output from the playground, hints, and the closing agent hand-off shown as text | A person new to feature maps finishes it from the text alone, and their pull requests fail and pass as planned |

## References

- [FE_BE_APPLICATION_FEATURE_MAP.md](FE_BE_APPLICATION_FEATURE_MAP.md): the guide, the answer key, and the source of the talk's quotations
- The 15million tutorial and its repository (`../15million`): the format, tasks with hint files, and the walkthrough harness
- Lauren Tan, *All Code Is Slop (Except Mine)*, AI Engineer Code Summit: [youtu.be/O_zcc6Xl12g](https://youtu.be/O_zcc6Xl12g)
