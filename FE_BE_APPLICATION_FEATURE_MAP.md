# Feature Map for a React + Django Application (implementation guide)

**Status:** an implementation guide, written on 2026-12-06 and revised on 2026-12-07, when a review for use as a learning lab's source fixed the worked example's tests, filled gaps in the checks' rules, and added the app's own CLI (§5.4). It is based on Lauren Tan's talk *All Code Is Slop (Except Mine)* (AI Engineer Code Summit, [youtu.be/O_zcc6Xl12g](https://youtu.be/O_zcc6Xl12g)) and on the source of the pstack skills it points to ([github.com/cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack), MIT). Every technical fact the guide relies on was checked against the named versions on that date (Appendix B), and the versions follow Appendix C.

**Who it is for:** someone who has never built a feature map. They need to be able to run their React (TypeScript) frontend and Django API locally, and to edit the CI configuration. They do not need any Playwright experience.

**The primary goal** is a feature map that earns its keep in CI, the way the talk describes. It lists everything a user can do in the app, as journeys. A fast check fails any pull request that adds API surface or a page without putting it on the map. Every journey runs against a fresh copy of the app, and the screenshots, videos, page snapshots, and stored data it produces become the evidence that reviewers and agents look at.

**The secondary goal** is to use the data the map collects to choose critical user journeys (CUJs) and to set SLOs for them (§10). That part depends entirely on the map, so it comes last.

---

## Decisions

These are settled, and are not to be reopened without a reason:

- **A feature is a user journey,** such as "create a task" or "invite a teammate". API endpoints and pages are not features. They are the journey's **entry points** (where a user or client starts) or its **dependencies** (what the journey calls on the way).
- **Every gate is deterministic.** CI runs the same checks the same way every time. Nothing in the pull-request path depends on an agent's judgment or on random input. Randomized exploration belongs in nightly runs (§13), and whatever it finds becomes a fixed test.
- **Canonical IDs come from the code, and you copy them rather than type them.** A backend endpoint's ID is `METHOD route`, where `route` is the exact string that Django puts in `request.resolver_match.route`. OpenTelemetry puts that same string in `http.route`, so the map's IDs match production metrics with no translation (§10). A frontend route's ID is its React Router path pattern.
- **Journeys are executable.** Each journey has a Markdown file that records its facts, and a Playwright spec that holds its steps. The spec's tests are tagged with the journey's sub-feature IDs, and CI checks that the tags and the map match exactly.
- **The map is a ratchet.** On the first day, everything not yet mapped goes into `pending.yaml`. From then on, CI blocks new unmapped surface, and the pending list can only get shorter. This follows the talk's advice: "start with a lint rule to prevent new occurrences of anti-patterns and then clean up those old patterns as well" (15:18).
- **Journeys run against a verify stack.** That is a throwaway copy of the app with production-style settings, the production frontend build, and the same database major version as production. Each run starts from empty, migrates, and loads the same seed data.
- **Every sub-feature leaves proof:** a full-page screenshot and an ARIA snapshot (an accessibility-tree snapshot) of the final state. When it changes data, it also leaves a read-only second look at the stored rows. Playwright traces and video are on for every test.
- **Tooling:** the map tools and journey tests are TypeScript compiled with `tsc` in strict mode, on Node.js 26 LTS. The Django-side helpers live in the backend's existing uv project. The Django code in this guide was checked on Django 5.2 LTS with Django REST framework 3.18.
- **People and agents drive the app with its own CLI.** `taskboard` signs in as seed users, clicks and fills by role and accessible name only, and prints the page and the API calls that each action caused (§5.4). It belongs to the app, not to the map. The repository's `verify` CLI runs the stack (§5.3), and `playwright-cli` covers anything generic (§9.1).
- **CUJs and SLOs are derived from the map.** A CUJ is a journey marked with a tier. An SLO names the journey's endpoints by their map IDs, and CI checks that the SLO still covers everything the journey depends on.

---

## 1. Why a feature map

In the talk, Lauren Tan's team keeps a feature map inside their "runtime verification" skill. She describes it like this:

> "basically kind of like a site map of all of the features that are available in your application from the user's point of view. And so with this, agents don't need to guess when you say, you know, the thingy in the left sidebar, it gives you some shared vocabulary." (10:16)

The slide draws it as three steps: **what features exist**, **how users reach it**, and **what proves it works**. A second box beside it reads **CLI: drive the real app**, and both point to **agent checks its own work**. In this guide, that second box is the app's own CLI (§5.4).

Three other points from the talk shape this guide:

- **Review evidence, not just diffs.** "Our code review process has now really shrunk into looking at verification artifacts instead. So things like videos, screenshots, diagrams" (9:53). The journeys job attaches exactly those artifacts to every pull request.
- **Deterministic checks beat written rules.** "Whenever you're correcting your agent, think about how you can make that a deterministic check instead of adding another line to your rules or your agents.md because it's far more reproducible when it's in code" (3:03). That is why the map is checked by CI, not by an occasional audit.
- **Fix the loop before automating it.** "If your inner coding loop produces slop, then automating that loop just produces more slop" (15:42). The map and its checks are the inner loop. Anything automated later builds on them.

**How this differs from pstack.** pstack's `/create-verification-skill` writes a feature map as prose that agents read. Its `/maintain-verification-skill` keeps the map current: an agent reads the source and drives every feature. This guide keeps pstack's structure and its proof standards (§4.5). It replaces the agent audit with CI checks that give the same answer every time, and it turns the "how to drive it" prose into Playwright tests.

---

## 2. Words used in this guide

| Word | Meaning |
| --- | --- |
| **Journey** | One thing a user sets out to do and can finish, such as "create a task". One Markdown file in `verification/features/`. |
| **Sub-feature** | One variation of a journey with its own observable outcome: the happy path, a refusal, a permission check, or an edge case. Each has an ID, and is proved by one or more tagged tests. |
| **Entry point** | Where a journey can start: a page (frontend route), an API endpoint that clients call directly, a management command, an inbound webhook, a scheduled task, or a link in an email. |
| **Dependency** | An API endpoint the journey calls on the way, even though nobody starts the journey there. |
| **Inventory** | The complete list of backend endpoints and frontend routes, produced by code rather than by hand. |
| **Ignore list** | Surface that is not part of any user journey, such as health checks or the Django admin. Every entry needs a written reason. |
| **Pending list** | Surface that is not mapped yet. It is written once on day one, and after that it can only get shorter. |
| **Verify stack** | The throwaway copy of the app that journeys run against. |
| **Seed** | The fixed users and data that every journey starts from. It is never changed by a test. |
| **Doctor** | One read-only command that answers "is this verify stack the one I think it is, and is it ready?" |
| **Proof / evidence** | What a test leaves behind for people to inspect: screenshots, ARIA snapshots, read-backs, video, and traces. |
| **Read-back** | A read-only second look at the rows a journey stored, printed as JSON by a management command. |
| **Gate** | A CI check that fails the pull request. |
| **CUJ** | Critical user journey: a journey the business has decided must keep working, marked with a tier. |
| **SLI / SLO** | A service level indicator (a measured ratio of good events to all events) and a service level objective (the target for that ratio over a window, such as 99.5% over 28 days). |

---

## 3. The worked example: Taskboard

The examples use a small, made-up app called **Taskboard**:

- **Frontend:** a React single-page app using React Router.
- **Backend:** a Django REST framework API under `/api/`.
- **Journeys:** sign in, create a project, create a task, assign a task (which emails the assignee), search tasks, and invite a teammate.
- **Seed users:** `alice@example.test` owns the "Seed project", `bob@example.test` is a member of it, and `mallory@example.test` has no access to it. The `.test` domain is reserved and never delivers mail.

Some IDs from the inventory:

```text
GET api/me/
GET api/projects/
POST api/projects/
GET api/projects/<int:project_id>/tasks/
POST api/projects/<int:project_id>/tasks/
GET api/projects/<int:project_id>/tasks/<str:pk>/
PATCH api/projects/<int:project_id>/tasks/<str:pk>/
```

And some frontend route patterns: `/login`, `/projects`, `/projects/:projectId/tasks`, `/projects/:projectId/tasks/:taskId`.

Substitute your own app's names everywhere. Nothing in the guide depends on Taskboard.

---

## 4. What the map is made of

### 4.1 Repository layout

```text
cli/                              the app's own CLI (§5.4): part of the app, not of the map
  src/taskboard.ts                sign-in, open, snapshot, aria-click, aria-fill, screenshot, close
  .state/                         gitignored; one browser profile and screenshot trail per stack
  package.json                    with a committed package-lock.json
backend/
  verify_support/                 a small Django app, installed only in verify settings
    middleware.py                 adds the X-Route header
    management/commands/
      feature_inventory.py        prints every endpoint ID as JSON
      verify_seed.py              creates the seed; --check only looks
      verify_readback.py          prints stored rows as JSON (read-only)
  taskboard/settings/verify.py    production settings, loosened only where verification needs it
frontend/
  src/routes/paths.json           every route pattern, as plain data
verification/
  features/
    README.md                     generated index; never edit by hand
    create-task.md                one file per journey
    ...
  ignore.yaml                     not a journey, with reasons
  pending.yaml                    not mapped yet; can only shrink
  slos/                           added in §10
  journeys/
    create-task.spec.ts           one spec per journey
    auth.setup.ts                 signs in each seed user once
    support/fixtures.ts           proof, read-back, observed calls
    tsconfig.json                 strict; used only for type-checking
  tools/
    src/feature-map.ts            the map checks and reports
    src/verify.ts                 up, doctor, seed, readback, journey, logs, down
    tsconfig.json
  compose.verify.yaml
  playwright.config.ts
  package.json                    with a committed package-lock.json
  artifacts/                      gitignored; reports, videos, traces, JSON
```

### 4.2 Canonical IDs

**Backend endpoints** are written `METHOD route`, using the exact string Django builds for `resolver_match.route`. Never type one. Run the inventory command (§6.1) and copy the line it prints. Some notes:

- **Prefer path-style router URLs.** Django REST framework's `DefaultRouter` makes regex routes, such as `api/projects/<int:project_id>/tasks/(?P<pk>[^/.]+)/$`. It also adds a second "format suffix" route (such as `tasks.json`) for every endpoint. `SimpleRouter(use_regex_path=False)` gives `api/projects/<int:project_id>/tasks/<str:pk>/` instead, with no suffix routes. That halves the number of IDs and makes them readable. It does change matching a little: `<str:pk>` accepts dots and `[^/.]+` does not. Run your tests after the switch, and set `lookup_value_converter` on a viewset if you need to.
- **Function views** have no declared methods, so the inventory lists them once with the method `*`. Such an ID covers every method: the checks treat an observed `GET healthz` as `* healthz` when the inventory lists that route only with `*`.
- **Quote IDs in YAML with single quotes.** Regex routes contain backslashes, and single quotes keep them literal: `'GET ^legacy/(?P<slug>[-\w]+)/$'`.

**Frontend routes** are React Router path patterns, kept in `frontend/src/routes/paths.json`. A JSON file is plain data, so the app imports it, the checker reads it, and no React code has to load in Node:

```json
{
  "login": "/login",
  "projects": "/projects",
  "taskList": "/projects/:projectId/tasks",
  "task": "/projects/:projectId/tasks/:taskId",
  "settings": "/settings"
}
```

```tsx
// frontend/src/routes/router.tsx
import { createBrowserRouter } from 'react-router';
import paths from './paths.json';

export const router = createBrowserRouter([
  { path: paths.login, element: <LoginPage /> },
  { path: paths.projects, element: <ProjectsPage /> },
  { path: paths.taskList, element: <TaskListPage /> },
  { path: paths.task, element: <TaskPage /> },
  { path: paths.settings, element: <SettingsPage /> },
]);
```

Keep full patterns in `paths.json`, even when the router nests routes. If routes are currently spread across `<Route path="...">` elements, gathering them into this file is the first refactor of the project. It is exactly the talk's point that structure should carry context. If you want CI to keep it that way, add a lint rule that rejects string-literal `path` values outside `paths.json`.

**Journeys and sub-features** use lowercase kebab-case. A sub-feature ID starts with its journey's ID, as in `create-task-happy` and `create-task-empty-title`, and IDs never repeat across the map.

### 4.3 A journey file

Each journey file has YAML frontmatter, which the tools read, and a short body, which people and agents read. Here is `verification/features/create-task.md`:

```markdown
---
id: create-task
title: Create a task
owner: tasks-team
actors: [bob, mallory]
entry_points:
  ui:
    - route: /projects/:projectId/tasks
      how: choose "New task" above the task list
  api:
    - 'POST api/projects/<int:project_id>/tasks/'
  other: []
depends_on:
  - 'GET api/me/'
  - 'GET api/projects/'
  - 'GET api/projects/<int:project_id>/tasks/'
sub_features:
  - id: create-task-happy
    kind: happy
    changes_data: true
    proves: the new task appears in the project's task list, and is stored open and unassigned
  - id: create-task-empty-title
    kind: failure
    changes_data: false
    proves: an empty title is refused with a message, and no task is stored
  - id: create-task-outsider-refused
    kind: permission
    changes_data: false
    proves: someone outside the project cannot see the project or add tasks to it
side_effects: []
---
# Create a task

A project member adds a task to a project's task list. The task starts open and unassigned.

## How users get here

- From a project's task list, choose **New task**.
- API clients call `POST /api/projects/{id}/tasks/` directly.

## Gotchas

- The task list refreshes after the create request returns. Wait for the new row; never sleep for a fixed time.
- Titles are trimmed, so a title of only spaces counts as empty.
- Outsiders get 404, not 403: the API hides projects a user isn't in.
```

The fields:

| Field | Required | Meaning | Checked by |
| --- | --- | --- | --- |
| `id` | yes | Kebab-case; must equal the file name | schema |
| `title` | yes | Must equal the body's `#` heading | schema |
| `owner` | yes | The team that answers questions about this journey. It is used again for SLOs. | schema |
| `actors` | yes | The seed users the journey's tests sign in as | schema |
| `entry_points.ui` | no | Frontend route patterns, each with one line of user-visible instructions | inventory, observed |
| `entry_points.api` | no | Endpoint IDs that clients call directly | inventory, observed |
| `entry_points.other` | no | `{kind: command, webhook, schedule, admin, or email-link; name}` | schema |
| `depends_on` | no | Endpoint IDs the journey calls on the way | inventory, observed |
| `sub_features` | yes | At least one `happy`, and at least one `failure` or `permission` | schema, test tags |
| `sub_features[].changes_data` | yes | `true` makes a read-back part of the proof | evidence |
| `sub_features[].proves` | yes | One sentence about the observable end state the tests assert | people |
| `sub_features[].prod_safe` | no | `true` lets §10's synthetic probe run it in production | §10 |
| `side_effects` | no | Emails, webhooks, and files the journey produces | people |
| `cuj` | no | Added in §10: `{tier, why, decided}` | §10 |

The body must contain `# <title>`, a one-paragraph summary, `## How users get here`, and `## Gotchas`. The steps live in the spec file, so the body has no "how to drive it" section.

### 4.4 `ignore.yaml` and `pending.yaml`

```yaml
# verification/ignore.yaml: surface that is not a user journey. Every entry needs a reason.
- match: '* healthz'
  reason: load balancer health check; carries the build's git SHA for the doctor
- prefix: 'admin/'
  reason: Django admin, used by staff only; not part of the product
- match: 'GET api/schema/'
  reason: OpenAPI document for client generation; no user reaches it
```

An entry has either `match`, which names one exact endpoint ID or `paths.json` route, or `prefix`, which covers every endpoint whose route starts with it, whatever the method. An entry that matches nothing fails `check` (§6.3 rule 5), so the list can't collect leftovers.

```yaml
# verification/pending.yaml: written once by `feature-map baseline`. Entries may be removed, never added.
# The file stays once written; when it is empty it reads `api: []` and `ui: []`.
api:
  - 'DELETE api/projects/<int:project_id>/tasks/<str:pk>/'
  - 'POST api/projects/<int:project_id>/invitations/'
ui:
  - /settings
```

Put `verification/ignore.yaml` under CODEOWNERS, so that adding to it needs a named reviewer. An ignore list with no review becomes a dumping ground.

### 4.5 How this relates to pstack's feature map

pstack's feature-map entries have four sections. This guide keeps all of them, and moves some of them into parts that tools can check:

| pstack section | Where it lives here |
| --- | --- |
| `Sub-features` (short IDs, one line each) | `sub_features` in the frontmatter, tied to test tags by CI |
| `How to get to it (user POV)` | `entry_points` (checked) and `## How users get here` (prose) |
| `Driving it with <harness>` | the journey's Playwright spec |
| `Gotchas` | `## Gotchas` |

pstack's proof standards apply unchanged:

- Use the real user path, never a test-only endpoint.
- Capture the action and the resulting state, not only the final screen.
- A change to data is proved by a read-only second look at what was stored.
- Never weaken a journey to make it pass.
- A journey that lists several entry points is not proved by driving only the convenient one.

---

## 5. Milestone 1: the app starts the same way every time

**Goal:** one command builds and starts a fresh copy of the app, and one more says whether it is ready. Everything later depends on this.

### 5.1 The verify stack

```yaml
# verification/compose.verify.yaml
name: ${VERIFY_PROJECT:-verify-local}
services:
  db:
    image: postgres:18.7            # the same major version as production
    environment:
      POSTGRES_PASSWORD: verify
      POSTGRES_DB: taskboard
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d taskboard"]
      interval: 2s
      retries: 30
  backend:
    build: ../backend
    environment:
      DJANGO_SETTINGS_MODULE: taskboard.settings.verify
      DATABASE_URL: postgres://postgres:verify@db:5432/taskboard
      GIT_SHA: ${GIT_SHA:?set GIT_SHA}
      VERIFY_PORT: ${VERIFY_PORT:-8080}
    depends_on:
      db: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz')"]
      interval: 2s
      retries: 30
  web:
    build:
      context: ../frontend
      args: { GIT_SHA: "${GIT_SHA}" }
    ports: ["127.0.0.1:${VERIFY_PORT:-8080}:80"]
    depends_on:
      backend: { condition: service_healthy }
  mailpit:                          # only if the app sends email
    image: axllent/mailpit:v1.34.1
    ports: ["127.0.0.1:${VERIFY_MAIL_PORT:-8025}:8025"]
```

Notes:

- **Use your production Dockerfiles** if you have them. The point is that what runs here is what runs in production.
- **Run the backend the way production does,** with the same WSGI or ASGI server, not `runserver`.
- **Serve the frontend's production build.** If production serves the single-page app and the API from one origin, do the same. The frontend image below is a sketch for apps that don't have one yet: Node.js 26 builds the bundle, and Caddy serves it and proxies `/api/` to Django.
- **Add Celery or Redis if the app uses them,** and run the worker the way production does.
- **Read settings the way your app does.** `DATABASE_URL` is only an example.

```dockerfile
# frontend/Dockerfile
FROM node:26-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
ARG GIT_SHA
RUN VITE_GIT_SHA="$GIT_SHA" npm run build \
 && printf '{"git_sha":"%s"}\n' "$GIT_SHA" > dist/version.json

FROM caddy:2.11.9
COPY Caddyfile /etc/caddy/Caddyfile
COPY --from=build /app/dist /srv
```

```text
# frontend/Caddyfile
:80 {
	handle /api/* {
		reverse_proxy backend:8000
	}
	handle /healthz {
		reverse_proxy backend:8000
	}
	handle {
		root * /srv
		try_files {path} /index.html
		file_server
	}
}
```

### 5.2 Verify settings and the support app

Start from production settings and loosen only what a local, plain-HTTP copy needs:

```python
# backend/taskboard/settings/verify.py
import os

from .production import *  # noqa: F401,F403 (start from production behaviour)

VERIFY_MODE = True
DEBUG = False
ALLOWED_HOSTS = ["*"]
SECURE_SSL_REDIRECT = False
SESSION_COOKIE_SECURE = False
CSRF_COOKIE_SECURE = False
_port = os.environ.get("VERIFY_PORT", "8080")
CSRF_TRUSTED_ORIGINS = [f"http://127.0.0.1:{_port}", f"http://localhost:{_port}"]
EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_HOST, EMAIL_PORT, EMAIL_USE_TLS = "mailpit", 1025, False
PASSWORD_HASHERS = ["django.contrib.auth.hashers.MD5PasswordHasher"]  # fast sign-ins; verify only
INSTALLED_APPS = [*INSTALLED_APPS, "verify_support"]
MIDDLEWARE = ["verify_support.middleware.RouteHeaderMiddleware", *MIDDLEWARE]
```

The middleware tells the journey tests which URL pattern served each request (§7.3):

```python
# backend/verify_support/middleware.py
class RouteHeaderMiddleware:
    """Verify settings only: name the URL pattern that served each response."""

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)
        match = getattr(request, "resolver_match", None)
        if match is not None and match.route:
            response["X-Route"] = f"{request.method} {match.route}"
        return response
```

The seed creates the fixed starting data, and running it twice changes nothing:

```python
# backend/verify_support/management/commands/verify_seed.py
from django.conf import settings
from django.core.management.base import BaseCommand, CommandError

SEED_USERS = {"alice": "owner", "bob": "member", "mallory": None}


class Command(BaseCommand):
    help = "Create the users and data every journey starts from. Safe to run twice."

    def add_arguments(self, parser):
        parser.add_argument("--check", action="store_true", help="Only report whether the seed is present.")

    def handle(self, *args, check=False, **options):
        if not getattr(settings, "VERIFY_MODE", False):
            raise CommandError("verify_seed only runs with the verify settings (VERIFY_MODE = True).")
        # For each user in SEED_USERS: get or create them with the shared verify password.
        # Then get or create "Seed project", owned by alice, with bob as a member.
        # With --check, create nothing; exit non-zero and name whatever is missing.
        ...
```

The read-back prints stored rows and never writes:

```python
# backend/verify_support/management/commands/verify_readback.py
from django.apps import apps
from django.conf import settings
from django.core import serializers
from django.core.management.base import BaseCommand, CommandError


class Command(BaseCommand):
    help = "Print stored rows as JSON: the read-only second look at a change."

    def add_arguments(self, parser):
        parser.add_argument("model", help="app_label.ModelName, for example tasks.Task")
        parser.add_argument("--where", action="append", default=[], metavar="FIELD=VALUE")

    def handle(self, *args, model, where, **options):
        if not getattr(settings, "VERIFY_MODE", False):
            raise CommandError("verify_readback only runs with the verify settings (VERIFY_MODE = True).")
        filters = dict(item.split("=", 1) for item in where)
        rows = apps.get_model(model)._default_manager.filter(**filters).order_by("pk")
        self.stdout.write(serializers.serialize("json", rows, indent=2))
```

Add a production `/healthz` that returns `{"git_sha": "<GIT_SHA>"}`, if the app doesn't have one already. It is useful in production as well, and the doctor needs it.

### 5.3 The `verify` CLI: up, doctor, down

`verification/tools/src/verify.ts` is a small TypeScript CLI. `tsc -p tools` compiles it to `tools/dist/verify.js`, and `package.json` exposes it as `npm run verify -- <command>`. Each command prints a short human-readable summary, or JSON when given `--json`. Its failure messages say what to do next.

| Command | What it does |
| --- | --- |
| `up` | Sets `GIT_SHA` from `git rev-parse HEAD`, then runs `docker compose -p $VERIFY_PROJECT -f compose.verify.yaml up -d --build --wait`, then `manage.py migrate --noinput` and `manage.py verify_seed` inside `backend`. |
| `doctor` | Runs the read-only checks below. It exits non-zero and names the failing check. |
| `seed` | Runs `verify_seed` again, after a run that changed seed data by mistake. |
| `readback <model> --where k=v` | Runs `verify_readback` and prints its JSON. |
| `inventory` | Runs `feature_inventory` inside `backend` and prints its JSON: the inventory of the build that is actually running. `check-run` needs it (§7.6). |
| `journey <id>` | Runs `npx playwright test --grep '@journey:<id>(?=\s\|$)'`. |
| `logs` | Prints `docker compose logs` for the stack. |
| `down` | Runs `docker compose -p $VERIFY_PROJECT down -v`. It removes only the stack this project started, and keeps `artifacts/`. |

The doctor's checks:

| Check | How | Fails when |
| --- | --- | --- |
| The stack is ours | `docker compose -p $VERIFY_PROJECT ps --format json` lists `db`, `backend`, and `web` running | nothing is running, or a different project is |
| Backend build | `GET /healthz` returns the `git_sha` of `HEAD` | the backend image is stale |
| Frontend build | `GET /version.json` returns the `git_sha` of `HEAD` | the bundle is stale |
| Verify mode | `GET /api/me/` while signed out has an `X-Route` header | the stack runs production settings |
| Migrations | `manage.py migrate --check` exits 0 | a migration is unapplied |
| Seed | `manage.py verify_seed --check` exits 0 | seed data is missing or was changed |
| Mail capture | `GET http://127.0.0.1:$VERIFY_MAIL_PORT/api/v1/messages` returns 200 | Mailpit is down (only if the app sends mail) |

Use a different `VERIFY_PROJECT` and `VERIFY_PORT` to run two stacks side by side, for example one per worktree.

### 5.4 The app's own CLI: drive it by accessible name

People and agents also need to drive the running app from a terminal: to look around, to see what an action calls, and to replay what a journey does. This is the talk's second box, "CLI: drive the real app". `playwright-cli` can drive any web page (§9.1), but a CLI that belongs to the app speaks its language. It knows the seed users, it reaches elements only by role and accessible name, and it reports each action in the terms the map uses.

`cli/src/taskboard.ts` is part of the app, not of the map. It knows nothing about journeys, the map's files, or the checks, so it is useful before the map exists and keeps working however the map changes. It compiles with `tsc`, like the verify tools, and installs as `taskboard`. If your app has no such CLI yet, build this one now. It is about 150 lines on top of Playwright's library.

| Command | What it does |
| --- | --- |
| `sign-in <user>` | Starts the stack's browser if it isn't running, and signs in as a seed user through the real sign-in page |
| `open <path>` | Goes to a path, as a user typing the address would |
| `snapshot` | Prints the ARIA snapshot of the page's `main` landmark: every role and accessible name a user can act on |
| `aria-click --role <role> --name <name>` | Clicks the one element with that role and accessible name |
| `aria-fill --label <label> --value <text>` | Fills the one field with that label |
| `screenshot [file]` | Saves a full-page screenshot |
| `close` | Stops the stack's browser |

Every command that acts prints the same short report. With `--show-header X-Route`, or `TASKBOARD_SHOW_HEADER=X-Route` in the environment, each call also shows that response header, which names the URL pattern that served it (§5.2):

```text
$ taskboard aria-click --role button --name "Create task"
did      click button "Create task"
page     /projects/1/tasks
calls    POST /api/projects/1/tasks/ -> 201   POST api/projects/<int:project_id>/tasks/
         GET  /api/projects/1/tasks/ -> 200   GET api/projects/<int:project_id>/tasks/
code     await page.getByRole('button', { name: 'Create task' }).click();
screen   cli/.state/verify-local/screens/004-click.png
```

How it behaves:

- **Role and accessible name only.** It accepts no CSS selectors, element positions, or test IDs. If it can't reach an element, the element has no accessible name, and that is an accessibility bug to fix in the app. Journey tests follow the same rule (§7.4). So the CLI, the tests, and the `how` lines in journey files all name things the same way, which is the shared vocabulary the talk describes (10:16).
- **Exactly one match.** When a role and name match no element, or several, the command fails and lists the elements that have that role, with their names.
- **Calls belong to one action.** It records responses from the start of the action until no request has been in flight for 500 ms, with a limit of 10 s. A quiet period like this is fine in a tool for looking around. It never belongs in a gate (§7.4).
- **Each action prints its Playwright line,** so walking a journey with the CLI drafts its spec (§7.4).
- **Each action saves a numbered screenshot,** so a session leaves a trail that someone else can look through.
- **One browser per stack.** The first command starts headless Chromium with a remote-debugging port bound to 127.0.0.1, and a profile in `cli/.state/$VERIFY_PROJECT/`. It leaves the browser running. Later commands attach with Playwright's `connectOverCDP` and detach when done, so the page and the signed-in session carry over (Appendix B). It targets the same `VERIFY_BASE_URL` or `VERIFY_PORT` as the tests, so it never drives a stack you didn't start.
- **`--json` on every command,** for agents.

**In the learning lab built from this guide** ([FEATURE_MAP_LAB_PLAN.md](FEATURE_MAP_LAB_PLAN.md)), `taskboard` comes with the app, as it would in a mature product, and learners write everything that belongs to the map. Its calls show only paths until a learner has written the route middleware and turned on `--show-header`. From then on, the same calls print as map IDs. The lab shows the screenshot folder in a browser tab, so learners can see what the headless browser sees.

### 5.5 Done when

1. From a fresh clone, `npm run verify -- up` and then `npm run verify -- doctor` succeed, locally and in a CI job.
2. **It can fail:** stop the `backend` container, and the doctor names the backend build check. Commit a change without restarting the stack, and it reports a stale build.
3. `npm run verify -- down` leaves nothing behind: `docker ps --filter label=com.docker.compose.project=$VERIFY_PROJECT` prints no containers.
4. `taskboard sign-in bob`, then `taskboard open /projects`, then `taskboard aria-click --role link --name "Seed project"` each print a page, calls, and a code line. The last two commands find the session that the first one signed in.
5. **The CLI can fail usefully:** `aria-click` with a name that isn't on the page exits non-zero and lists the names that are.

**Value in CI already:** a job that boots the stack catches broken migrations, settings, and builds before anyone merges them.

---

## 6. Milestone 2: the inventory and the ratchet

**Goal:** a gate that runs in about a minute and fails any pull request that adds an endpoint or a page without mapping it.

### 6.1 The backend inventory

```python
# backend/verify_support/management/commands/feature_inventory.py
import json

from django.core.management.base import BaseCommand
from django.urls import URLPattern, URLResolver, get_resolver


def _join(prefix: str, piece: str) -> str:
    # The same joining rule Django uses to build ResolverMatch.route.
    return piece if not prefix else prefix + piece.removeprefix("^")


def _view_class(callback):
    return getattr(callback, "view_class", None) or getattr(callback, "cls", None)


def _methods(callback) -> list[str]:
    actions = getattr(callback, "actions", None)  # DRF viewset routes
    if actions:
        return sorted(method.upper() for method in actions)
    cls = _view_class(callback)  # Django class-based views and DRF APIViews
    if cls is not None:
        return sorted(
            m.upper() for m in cls.http_method_names if m not in ("options", "head") and hasattr(cls, m)
        )
    return ["*"]  # function views: methods unknown, so the route is mapped as a whole


def _walk(patterns, prefix=""):
    for p in patterns:
        route = _join(prefix, str(p.pattern))
        if isinstance(p, URLResolver):
            yield from _walk(p.url_patterns, route)
        elif isinstance(p, URLPattern):
            target = _view_class(p.callback) or p.callback
            view = f"{target.__module__}.{target.__qualname__}"
            for method in _methods(p.callback):
                yield {"id": f"{method} {route}", "method": method, "route": route, "name": p.name, "view": view}


class Command(BaseCommand):
    help = "Print every endpoint as feature-map IDs (JSON), sorted."

    def handle(self, *args, **options):
        items = sorted(_walk(get_resolver().url_patterns), key=lambda item: item["id"])
        self.stdout.write(json.dumps(items, indent=2))
```

The join rule was tested against `resolve()` on Django 5.2.20 with DRF 3.18.3: nested `include()`, `DefaultRouter`, `SimpleRouter(use_regex_path=False)`, and `re_path()` all matched (Appendix B). If a future Django release changes how it builds the route string, §7.5's rule 6 fails on the first journey run, so a mismatch can't go unnoticed.

The command needs settings, but not a database, so the map-check job runs it with placeholder secrets.

### 6.2 The `feature-map` CLI

`verification/tools/src/feature-map.ts` compiles next to `verify.ts`. Its dependencies are `yaml` for frontmatter, `zod` for the schema, and `react-router`, which supplies `matchRoutes` so URLs are matched the way the app matches them. Pin `react-router` in `verification/package.json` to the frontend's exact version. The checker fails if the two lock files disagree.

| Command | What it does |
| --- | --- |
| `baseline` | Run once. Writes `pending.yaml` from the inventory and `paths.json`, minus whatever the ignore list and the map already cover. |
| `index` | Regenerates `features/README.md`, grouped by owner, with sub-feature counts and CUJ tiers. With `--check`, it fails if the file is out of date. |
| `check` | The static gate (§6.3). |
| `check-run` | The run gate, after the journeys (§7.5). |
| `report` | The CUJ catalogue (§10.2). |
| `slo-check`, `slo-queries` | §10.5. |

The frontmatter schema, as a sketch:

```ts
// verification/tools/src/schema.ts
import { z } from 'zod';

const Kebab = z.string().regex(/^[a-z0-9]+(-[a-z0-9]+)*$/);
const EndpointId = z.string().regex(/^(GET|POST|PUT|PATCH|DELETE|\*) \S+$/);

export const SubFeature = z.object({
  id: Kebab,
  kind: z.enum(['happy', 'failure', 'permission', 'edge']),
  changes_data: z.boolean(),
  proves: z.string().min(10),
  prod_safe: z.boolean().default(false),
}).strict();

export const Journey = z.object({
  id: Kebab,
  title: z.string(),
  owner: z.string(),
  actors: z.array(z.string()).min(1),
  entry_points: z.object({
    ui: z.array(z.object({ route: z.string().startsWith('/'), how: z.string() }).strict()).default([]),
    api: z.array(EndpointId).default([]),
    other: z.array(z.object({
      kind: z.enum(['command', 'webhook', 'schedule', 'admin', 'email-link']),
      name: z.string(),
    }).strict()).default([]),
  }).strict(),
  depends_on: z.array(EndpointId).default([]),
  sub_features: z.array(SubFeature).min(2),
  side_effects: z.array(z.string()).default([]),
  cuj: z.object({ tier: z.union([z.literal(1), z.literal(2)]), why: z.string(), decided: z.string() }).strict().optional(),
}).strict();
```

### 6.3 What `check` enforces

Each rule's failure message names the problem and the fix:

1. **Every journey file is valid.** It matches the schema, its file name equals its `id`, its body has the required headings, and its heading equals `title`.
2. **IDs are unique** across all journeys and sub-features. Each sub-feature ID starts with its journey's ID. Each journey has at least one `happy` sub-feature and at least one `failure` or `permission` sub-feature.
3. **Every endpoint in the inventory is in exactly one state:** mapped (in some journey's `entry_points.api` or `depends_on`), ignored (it matches `ignore.yaml`), or pending (it is in `pending.yaml`). Several journeys may share a mapped endpoint.
4. **Every route in `paths.json` is accounted for** in the same way, through `entry_points.ui`, the ignore list, or the pending list.
5. **No dead references.** Every endpoint ID and route the map mentions exists in the inventory or in `paths.json`, and every `ignore.yaml` entry matches at least one of them.
6. **Pending only shrinks.** Every entry in `pending.yaml` must also be in the base branch's copy (`git show <base>:verification/pending.yaml`), and no entry may be stale or already mapped. Only the pull request that commits the baseline finds no copy on its base. From then on the file must exist, and deleting it fails the check, so nobody can delete it in one pull request and write a longer one in the next.
7. **`features/README.md` is current.**
8. **Tests match the map exactly** (§7.4). This rule runs only when `check` is given `--tests` (§6.5 step 5). `npx playwright test --list --reporter=json` lists every test with its tags, without running anything. Every sub-feature needs at least one test tagged `@<sub-feature-id>`. Every test in the `journeys` project carries exactly one `@journey:<id>` tag and one sub-feature tag of that journey.

Here is the kind of message rule 3 prints. Write messages like this one: they say what to change, not only what is wrong:

```text
✗ New API surface is not on the map:
    POST api/projects/<str:pk>/archive/   (name: project-archive, view: projects.views.ProjectViewSet)
  Fix: add it to entry_points.api or depends_on in the journey it belongs to (verification/features/*.md).
       If no user or client ever reaches it, add it to verification/ignore.yaml with a reason.
       Do not add it to pending.yaml: pending only shrinks.
```

### 6.4 The map-check job

```yaml
# .github/workflows/feature-map.yml (part 1 of 2)
name: feature-map
on:
  pull_request:
  push:
    branches: [main]

jobs:
  map-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }   # "pending only shrinks" compares with the base commit
      - uses: astral-sh/setup-uv@v10
      - uses: actions/setup-node@v7
        with:
          node-version: 26
          cache: npm
          cache-dependency-path: verification/package-lock.json
      - name: Inventory the backend
        working-directory: backend
        env:
          DJANGO_SETTINGS_MODULE: taskboard.settings.verify
          SECRET_KEY: map-check-only
          DATABASE_URL: postgres://unused@localhost/unused
          GIT_SHA: ${{ github.sha }}
        run: |
          uv sync --frozen
          mkdir -p ../verification/artifacts
          uv run python manage.py feature_inventory > ../verification/artifacts/inventory.json
      - name: Build the tools and type-check the journeys
        working-directory: verification
        run: |
          npm ci
          npx tsc -p tools
          npx tsc -p journeys --noEmit
      - name: Check the map
        working-directory: verification
        run: |
          npx playwright test --list --reporter=json > artifacts/list.json
          node tools/dist/feature-map.js index --check
          node tools/dist/feature-map.js check \
            --inventory artifacts/inventory.json \
            --routes ../frontend/src/routes/paths.json \
            --tests artifacts/list.json \
            --base "${{ github.event.pull_request.base.sha || github.event.before }}"
```

The workflow uses GitHub Actions syntax. Gitea Actions and Forgejo Actions read the same syntax, but check that your runner supports these action major versions before you rely on them.

### 6.5 Do this in order

1. Add `verify_support`, the verify settings, and `paths.json` (§4.2, §5.2).
2. Run the inventory and read it. It is often the first complete list of the API anyone on the team has seen. Write `ignore.yaml` with a reason for each entry.
3. Write the first journey file by hand, without tests yet. Sign-in is a good first choice.
4. Run `feature-map baseline` once and commit the resulting `pending.yaml`.
5. Add the map-check job. Playwright only arrives in Milestone 3, so leave out the three parts that need it: the `tsc -p journeys` line, the `playwright test --list` line, and the `--tests` argument. Without `--tests`, `check` skips rule 8. §7.6 puts all three back.

### 6.6 Done when

1. `map-check` passes on `main`.
2. **It can fail:** on a scratch branch, a new URL pattern fails the job with the message from §6.3. So do a new entry in `paths.json` and a new line in `pending.yaml`. Removing each of them makes the job pass again.
3. The job summary prints the pending count. Track it over time, the way the talk charts its lint-rule count.

**Value in CI:** from this point on, the map can't fall further behind the code. Every new endpoint or page arrives already mapped.

---

## 7. Milestone 3: the first journeys, with evidence

**Goal:** three to five journeys run on every pull request and leave behind the evidence reviewers look at. CI also checks that each journey calls exactly the endpoints its file says it does.

### 7.1 Choose the first journeys

Pick the journeys that would hurt most if they broke, and that people use most. Sign-in is nearly always one. Then pick the journey that makes the product worth having (for Taskboard, create a task), and one that recently broke. Map them fully, with every sub-feature, before starting more. A few complete journeys teach more than many shallow ones.

### 7.2 Playwright setup

```ts
// verification/playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './journeys',
  forbidOnly: true,
  retries: 1,              // a retry only tells "flaky" apart from "broken"...
  failOnFlakyTests: true,  // ...because the run fails either way
  reporter: [
    ['list'],
    ['html', { open: 'never', outputFolder: 'artifacts/report' }],
    ['json', { outputFile: 'artifacts/results.json' }],
  ],
  outputDir: 'artifacts/test-output',
  use: {
    baseURL: process.env.VERIFY_BASE_URL ?? `http://127.0.0.1:${process.env.VERIFY_PORT ?? '8080'}`,
    trace: 'on',
    video: 'on',
    screenshot: 'on',
  },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    { name: 'journeys', use: { ...devices['Desktop Chrome'] }, dependencies: ['setup'] },
  ],
});
```

Each seed user signs in once, through the real sign-in page, and the session is saved for reuse:

```ts
// verification/journeys/auth.setup.ts
import { test as setup } from '@playwright/test';

for (const user of ['alice', 'bob', 'mallory'] as const) {
  setup(`sign in as ${user}`, async ({ page }) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill(`${user}@example.test`);
    await page.getByLabel('Password').fill(process.env.VERIFY_PASSWORD ?? 'verify-password');
    await page.getByRole('button', { name: 'Sign in' }).click();
    await page.waitForURL('**/projects');
    await page.context().storageState({ path: `.auth/${user}.json` });
  });
}
```

The checks ignore tests in the `setup` project. Add `.auth/` and `artifacts/` to `.gitignore`.

### 7.3 Fixtures: what was called, and the proof

```ts
// verification/journeys/support/fixtures.ts
import { test as base, expect, type APIResponse, type TestInfo } from '@playwright/test';
import { execFileSync } from 'node:child_process';

export type Readback = { model: string; where: Record<string, string> };
type Observed = { api: string[]; direct: string[]; ui: string[] };
type ApiCall = (method: string, path: string, data?: unknown) => Promise<APIResponse>;

const compose = ['compose', '-p', process.env.VERIFY_PROJECT ?? 'verify-local', '-f', 'compose.verify.yaml'];

export function readback({ model, where }: Readback): unknown[] {
  const filters = Object.entries(where).flatMap(([field, value]) => ['--where', `${field}=${value}`]);
  const out = execFileSync('docker', [...compose, 'exec', '-T', 'backend',
    'python', 'manage.py', 'verify_readback', model, ...filters], { encoding: 'utf8' });
  return JSON.parse(out) as unknown[];
}

// A name no other test, retry, or earlier run has used. testInfo.testId alone repeats on
// every run, and the stack keeps its rows between runs. No assertion depends on the time.
export function uniqueName(testInfo: TestInfo, label: string): string {
  return `${label} ${testInfo.testId}-${testInfo.retry}-${Date.now()}`;
}

function endpointId(method: string, url: string, status: number, xRoute: string | undefined): string {
  return xRoute ?? `UNRESOLVED ${method} ${new URL(url).pathname} -> ${status}`;
}

export const test = base.extend<{ observed: Observed; api: ApiCall; proof: (name: string, rb?: Readback) => Promise<unknown[]> }>({
  observed: [async ({ page, baseURL }, use, testInfo) => {
    const observed: Observed = { api: [], direct: [], ui: [] };
    const apiPrefix = new URL('/api/', baseURL!).href;
    page.on('response', (response) => {
      const route = response.headers()['x-route'];
      if (route || response.url().startsWith(apiPrefix)) {
        observed.api.push(endpointId(response.request().method(), response.url(), response.status(), route));
      }
    });
    page.on('framenavigated', (frame) => {
      if (frame === page.mainFrame()) observed.ui.push(new URL(frame.url()).pathname);
    });
    await use(observed);
    await testInfo.attach('observed.json', { body: JSON.stringify(observed, null, 2), contentType: 'application/json' });
  }, { auto: true }],

  // Calls the API the way a client does, with the signed-in user's session.
  api: async ({ request, observed }, use) => {
    await use(async (method, path, data) => {
      const { cookies } = await request.storageState();
      const csrf = cookies.find((cookie) => cookie.name === 'csrftoken')?.value;
      const response = await request.fetch(path, { method, data, headers: csrf ? { 'X-CSRFToken': csrf } : {} });
      observed.direct.push(endpointId(method, response.url(), response.status(), response.headers()['x-route']));
      return response;
    });
  },

  proof: async ({ page }, use, testInfo) => {
    await use(async (name, rb) => {
      await testInfo.attach(`proof-${name}.png`, { body: await page.screenshot({ fullPage: true }), contentType: 'image/png' });
      await testInfo.attach(`proof-${name}.aria.yml`, { body: await page.locator('main').ariaSnapshot(), contentType: 'text/yaml' });
      if (!rb) return [];
      const rows = readback(rb);
      await testInfo.attach(`proof-${name}.readback.json`, { body: JSON.stringify(rows, null, 2), contentType: 'application/json' });
      return rows;
    });
  },
});

export { expect };
```

Why each part matters:

- **`X-Route` comes from Django itself,** so the IDs in `observed.json` are the same strings as the inventory's. Nothing has to translate between them. Playwright reads headers at the network layer, so a split-origin app doesn't need CORS to expose the header.
- **`framenavigated` fires on client-side navigation.** That includes React Router's `pushState` page changes, so `observed.ui` records every page the journey visited (Appendix B).
- **`UNRESOLVED` marks a request that Django didn't match to a URL pattern:** a 404, or a redirect added by `APPEND_SLASH`. The run gate fails on it, because it usually means the frontend calls a URL that doesn't exist.
- **`api` calls an endpoint directly, the way a client does.** It uses Playwright's `request` fixture, which carries the cookies from the test's `storageState`, and sends the CSRF header that Django's session authentication requires. Its calls go into `observed.direct`, which is how `check-run` knows that an API entry point was driven directly (§7.5 rule 7). If your API clients use tokens instead, authenticate the way they do.
- **`proof` snapshots the page's `main` landmark,** so every page needs one `<main>` element. Adding it where it's missing fixes an accessibility gap as well.

### 7.4 A journey spec

```ts
// verification/journeys/create-task.spec.ts
import { test, expect, readback, uniqueName } from './support/fixtures';

test.describe('create-task', { tag: '@journey:create-task' }, () => {
  test.describe('as a project member', () => {
    test.use({ storageState: '.auth/bob.json' });

    test('a member creates a task from the task list', { tag: '@create-task-happy' }, async ({ page, proof }, testInfo) => {
      const title = uniqueName(testInfo, 'Water the plants');
      await page.goto('/projects');
      await page.getByRole('link', { name: 'Seed project' }).click();
      await page.getByRole('button', { name: 'New task' }).click();
      await page.getByLabel('Title').fill(title);
      await page.getByRole('button', { name: 'Create task' }).click();
      await expect(page.getByRole('listitem').filter({ hasText: title })).toBeVisible();
      const rows = await proof('created', { model: 'tasks.Task', where: { title } });
      expect(rows).toHaveLength(1);
      expect(rows[0]).toMatchObject({ fields: { status: 'open', assignee: null } });
    });

    test('a blank title is refused and nothing is stored', { tag: '@create-task-empty-title' }, async ({ page, proof }) => {
      await page.goto('/projects');
      await page.getByRole('link', { name: 'Seed project' }).click();
      await page.getByRole('button', { name: 'New task' }).click();
      await page.getByLabel('Title').fill('   ');                       // only spaces counts as empty
      await page.getByRole('button', { name: 'Create task' }).click();
      await expect(page.getByText('Give the task a title')).toBeVisible();
      const rows = await proof('refused', { model: 'tasks.Task', where: { title__regex: '^\\s*$' } });
      expect(rows).toHaveLength(0);
    });
  });

  test.describe('as an outsider', () => {
    test.use({ storageState: '.auth/mallory.json' });

    test('an outsider can neither see the project nor add a task to it', { tag: '@create-task-outsider-refused' }, async ({ page, api, proof }, testInfo) => {
      await page.goto('/projects');
      await expect(page.getByText('You are not in any projects yet')).toBeVisible();   // the list has loaded
      await expect(page.getByRole('link', { name: 'Seed project' })).toHaveCount(0);
      const [project] = readback({ model: 'projects.Project', where: { name: 'Seed project' } }) as { pk: number }[];
      const title = uniqueName(testInfo, 'Outsider task');
      const response = await api('POST', `/api/projects/${project.pk}/tasks/`, { title });
      expect(response.status()).toBe(404);   // hidden, not merely forbidden; a missing CSRF token would also give 403
      const rows = await proof('refused', { model: 'tasks.Task', where: { title } });
      expect(rows).toHaveLength(0);
    });
  });
});
```

The two refusals pass a read-back even though their sub-features have `changes_data: false`. That is how a test proves the "nothing is stored" half of its `proves` sentence. `--where` hands its lookups straight to Django's `filter()`, so `title__regex` finds a blank title whatever was typed. The outsider test reads the seed project's ID back instead of guessing it: reading is allowed, and only the step being proved has to go the way a user goes.

Rules for writing journey tests:

- **Find elements the way a user does,** with `getByRole`, `getByLabel`, and `getByText`. Never use CSS classes or element positions. If an element has no accessible name, give it one in the app. That fixes an accessibility bug as well.
- **Wait for what the user waits for,** using `expect(...)` assertions or `expect.poll(...)` for read-backs and email. Never use `waitForTimeout`.
- **Create your own data and name it with `uniqueName`.** Never change seed data. Tests in the same run share one database, and the stack keeps its rows between runs, so a name has to differ across tests, retries, and runs.
- **Wait for the page to load before asserting that something is absent.** `toHaveCount(0)` passes at once on a page that hasn't fetched its data yet. First wait for something that only appears after loading, such as an empty-state message.
- **Assert the outcome named in `proves`, all of it.** If a test can't assert it, the `proves` sentence is wrong, or the journey is.
- **Drive every API entry point directly.** At least one test calls each endpoint in `entry_points.api` with `api`, the way a client would. `check-run` enforces this (§7.5 rule 7).
- **Never weaken a journey to make it pass.** If the app fails a journey, that is a finding. Record it in `## Gotchas` and open an issue.

To draft a new test quickly, walk the journey with `taskboard` (§5.4). Each action prints its Playwright line, already written with roles and labels, and `snapshot` shows the names to assert on. Paste the lines into the spec, then add the assertions and proof. `playwright-cli` can also record a session as code (`recording-start`, `recording-stop`), but you then have to rewrite its locators to use roles and labels.

### 7.5 What `check-run` enforces

`check-run` reads `artifacts/results.json`, including each test's `observed.json` and proof attachments, together with the inventory of the running build and `paths.json`. It first rewrites each observed ID to its inventory form, so `GET healthz` becomes `* healthz` when the inventory lists that route only with `*` (§4.2). Then it checks:

1. **Every sub-feature passed.** A flaky result counts as a failure.
2. **Evidence exists.** Every test has at least one `proof-*.png` and one `proof-*.aria.yml`. Every test of a sub-feature with `changes_data: true` also has a `proof-*.readback.json`.
3. **Observed calls equal declared calls.** For each journey, the endpoints its tests called, from pages or through `api`, must be exactly the endpoints in its `entry_points.api` and `depends_on`. There are two ways this fails:
   - Called but not declared: "journey `create-task` called `GET api/projects/<int:project_id>/labels/`, which isn't in its `depends_on`."
   - Declared but never called: the file is stale, or a sub-feature is missing.
4. **No `UNRESOLVED` calls.**
5. **Entry pages were really visited.** Every `entry_points.ui` route of a journey appears in that journey's `observed.ui`, matched with `matchRoutes` against `paths.json`.
6. **Every observed endpoint ID exists in the inventory.** This is the self-check that catches the inventory and Django ever disagreeing about route strings.
7. **API entry points were called directly.** Every endpoint in a journey's `entry_points.api` appears in some test's `observed.direct`. A page that happens to call the endpoint doesn't show that clients can use it. This makes pstack's rule mechanical: a journey with several entry points is not proved by driving only the convenient one (§4.5).

It writes a table of journeys and sub-features, with pass or fail for each, to the job summary and to its own output, because not every CI system displays a step summary.

### 7.6 The journeys job

```yaml
# .github/workflows/feature-map.yml (part 2 of 2)
  journeys:
    needs: map-check
    runs-on: ubuntu-latest
    env:
      VERIFY_PROJECT: verify-${{ github.run_id }}-${{ github.run_attempt }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 26
          cache: npm
          cache-dependency-path: verification/package-lock.json
      - name: Install tools and the browser
        working-directory: verification
        run: |
          npm ci
          npx tsc -p tools
          npx playwright install --with-deps chromium
      - name: Start the verify stack
        working-directory: verification
        run: |
          npm run verify -- up
          npm run verify -- doctor
          mkdir -p artifacts
          npm run --silent verify -- inventory > artifacts/inventory.json
      - name: Run every journey
        working-directory: verification
        run: npx playwright test
      - name: Check what the journeys did
        if: ${{ !cancelled() }}
        working-directory: verification
        run: |
          node tools/dist/feature-map.js check-run \
            --results artifacts/results.json \
            --inventory artifacts/inventory.json \
            --routes ../frontend/src/routes/paths.json \
            --summary "$GITHUB_STEP_SUMMARY"
      - name: Keep the stack logs
        if: failure()
        working-directory: verification
        run: npm run --silent verify -- logs > artifacts/stack.log
      - uses: actions/upload-artifact@v7
        if: ${{ !cancelled() }}
        with:
          name: journey-evidence
          path: verification/artifacts
          retention-days: 14
      - name: Stop the stack
        if: always()
        working-directory: verification
        run: npm run verify -- down
```

Once this job passes, put back the three parts of map-check that §6.5 step 5 left out, so that rule 8 applies to every journey.

### 7.7 Reviewing the evidence

Add this to the pull request template:

```markdown
## Evidence
- Journeys this change touches: <!-- from the map-check summary, or "none" -->
- [ ] I opened the `journey-evidence` report for each one and watched the video or stepped through the trace.
```

To look at it, download the artifact and run `npx playwright show-report artifacts/report`. Each test shows its video, its screenshots, its ARIA snapshot, its read-back, and a trace you can step through.

### 7.8 Done when

1. Each pull request's `journey-evidence` artifact holds a video, screenshots, an ARIA snapshot, and (where data changes) a read-back for every sub-feature.
2. **Each gate is shown to fail once,** on a scratch branch:
   - Rename the "Create task" button, and `create-task-happy` fails, with a trace showing where.
   - Make the task page fetch one more endpoint, and `check-run` names it as called but not declared.
   - Delete a test, and `check` names the sub-feature with no test.
   - Remove the `readback` from a `changes_data: true` test, and `check-run` names the missing evidence.
   - Delete the outsider test's `api` call, and `check-run` names `POST api/projects/<int:project_id>/tasks/` as an API entry point that no test called directly. The weakened test still passes on its own, which is why the rule exists.
3. Revert each break and everything passes again.

**Value in CI:** reviewers look at what the change does, not only at its diff. A change that silently stops a page from calling an endpoint, or starts calling a new one, can't merge without updating the map.

---

## 8. Milestone 4: complete the map and keep it honest

**Goal:** an empty pending list, and every mapped endpoint and page exercised by a passing test.

### 8.1 Burn down the pending list

Work through `pending.yaml` one group at a time:

1. **Take one entry and find who reaches it.** Search the frontend for the API path, and ask the team. It belongs either to an existing journey (add it to `depends_on` or `entry_points`), to a new journey (write the file and its spec), or nowhere (add it to `ignore.yaml` with a reason, or delete the dead code). Deleting dead code is the best outcome: in pstack's words, subtract before you add.
2. **Give each journey a happy sub-feature, and at least one failure or permission sub-feature.** Good failure cases are the ones a user actually hits: invalid input, missing permission, a conflict such as a duplicate name, and data that's gone.
3. **Remove the entry from `pending.yaml` in the same pull request.** The checker requires it.

Splitting this work by owner, and holding a weekly review of the pending count, keeps it moving.

### 8.2 Turn on exercised coverage

Add two rules to `check-run`. This milestone is done when they pass:

- Every endpoint in any journey's `entry_points.api` or `depends_on` was observed in some test.
- Every route in `paths.json` that isn't ignored was observed in some journey's `observed.ui`.

Entry points of kind `command`, `webhook`, and `schedule` need their own tests:

- **Commands:** the test runs the command through `docker compose exec` and asserts on its output and a read-back.
- **Webhooks:** the test posts a correctly signed payload, which shows up in `observed.api` through `X-Route`.
- **Scheduled tasks:** the test runs the task's function directly, the same way production's scheduler would.

### 8.3 Flaky tests

- A flaky result fails the run (§7.2).
- The only exception is a test marked `test.fixme` with an annotation `{ type: 'quarantined-until', description: '2027-01-15' }` and an issue link. `check-run` fails once the date has passed, so a quarantine can't be forgotten.
- Flakiness nearly always comes from shared data, fixed sleeps, or depending on test order. Fix the cause. Never raise the retry count.

### 8.4 When the suite gets slow

Past about ten minutes, split the journeys across machines with `npx playwright test --shard=1/3` (and 2/3, 3/3) in a matrix. Each shard needs its own stack, so give each one its own `VERIFY_PROJECT`. Running only the journeys a change affects is a later optimization (§13).

### 8.5 Done when

`pending.yaml` is empty. Exercised coverage is complete, apart from the ignore list. Nothing is quarantined, or every quarantine has a future date and an open issue.

---

## 9. Milestone 5: agents verify their own work

**Goal:** a coding agent can find the journeys a change touches, run them, and attach the evidence to its pull request, without any setup conversation. This is the talk's "agent checks its own work".

### 9.1 Tools

- **The app's own `taskboard` CLI for driving the app** (§5.4): `sign-in`, `open`, `snapshot`, `aria-click`, `aria-fill`, `screenshot`, and `close`, each with `--json`. Its short reports are what the talk means by building a CLI the agent reuses, "which cuts down on token usage" (10:39).
- **The repository's `verify` CLI for the stack** (§5.3): `up`, `doctor`, `seed`, `readback`, `inventory`, `journey`, `logs`, and `down`, each with `--json`.
- **`playwright-cli` (0.1.25) for anything generic,** such as recording a session as code, mocking network responses, or pages outside the app. It keeps a named browser session (`-s=<name>`) open across commands. It takes page snapshots that agents can act on, clicks and fills by snapshot reference or by a Playwright locator such as `getByRole(...)`, takes screenshots, records video and traces, and lists network requests. `playwright-cli install --skills` installs its agent skill for Claude Code and other agents. Pin the exact version: it is still below 1.0.

### 9.2 The project skill

Write `.claude/skills/verify-taskboard/SKILL.md` for Claude Code, or the same file under `.cursor/skills/` for Cursor. It is short, because the map and the specs carry the detail. Appendix D.3 has a skeleton. It covers:

- **Launch:** `npm run verify -- up` from `verification/`. Use your own `VERIFY_PROJECT` and `VERIFY_PORT`, and never drive a stack you didn't start.
- **Doctor:** run it first, and again whenever anything looks wrong.
- **Find the journeys:** read `verification/features/README.md`, then the journey files whose `entry_points` or `depends_on` mention the endpoints or pages you changed.
- **Drive:** `npm run verify -- journey <id>` runs a journey's tests. Use `taskboard` to explore, and to reproduce something no test covers yet. Its calls name the endpoints, and the map says which journeys depend on them.
- **Evidence:** link the `journey-evidence` artifact in the pull request description, and list the journeys you ran.
- **Change the map with the code:** if `map-check` says new surface is unmapped, add it to the right journey, together with a sub-feature and a test. Never add it to `pending.yaml`.
- **Clean up:** `npm run verify -- down`. Evidence in `artifacts/` stays.

pstack's `/create-verification-skill` can draft this file. In Claude Code, read pstack's `docs/harness/claude-code.md` first, because it maps Cursor's names to Claude Code's. Then edit the draft to point at this guide's formats.

### 9.3 Corrections become checks

When you correct an agent about how a journey should behave, don't add a sentence to `AGENTS.md`. Add a sub-feature and a test, or a rule in `feature-map check`. Then the correction holds for every agent and every person, and the next attempt fails in CI instead of in review. This is the talk's 3:03 rule, applied to journeys.

### 9.4 Done when

An agent is given only "add <feature>; verify it with the verify skill and show evidence". The pull request it opens passes `map-check` and `journeys`, the map is updated, and the description links the evidence.

---

## 10. From the map to critical user journeys and SLOs

This is the secondary goal. Start once Milestone 3 is done. It is easier still after Milestone 4.

### 10.1 What the map already provides

| SLO question | Where the answer comes from |
| --- | --- |
| What can users do? | The journey files |
| Who owns each journey? | `owner` |
| Where do users start? | `entry_points` |
| What does each journey rely on? | `entry_points.api` and `depends_on`, which CI holds equal to what the tests observed (§7.5) |
| Which endpoints does a failure take down? | The same data read the other way: the journeys that depend on each endpoint |
| What does "worked" mean? | `sub_features[].proves` for the `happy` sub-features |
| What do users see when it fails? | The `failure` and `permission` sub-features |
| Can it be probed in production? | `prod_safe` |

The only data the map can't supply is traffic: how often each journey happens. That comes from production metrics. Because endpoint IDs equal `http.route`, it is one query away (§10.4).

### 10.2 The catalogue report

`feature-map report` writes a Markdown handout for the workshop. With `--traffic traffic.json`, a file of seven-day request counts per endpoint ID, it also estimates each journey's volume from its entry endpoints.

```markdown
## Journeys
| Journey | Owner | Sub-features (happy / failure / permission) | Endpoints | Pages | Requests, 7 days | CUJ |
| --- | --- | --- | --- | --- | --- | --- |
| sign-in | identity | 1 / 2 / 1 | 3 | 1 | 41,210 | — |
| create-task | tasks-team | 1 / 1 / 1 | 4 | 1 | 18,904 | — |
| assign-task | tasks-team | 1 / 1 / 1 | 5 | 2 | 6,377 | — |

## Endpoint fan-in (how many journeys depend on each endpoint)
| Endpoint | Journeys |
| --- | --- |
| GET api/me/ | 6: sign-in, create-project, create-task, assign-task, search-tasks, invite-teammate |
| GET api/projects/ | 5: create-project, create-task, assign-task, search-tasks, invite-teammate |
| GET api/projects/<int:project_id>/tasks/ | 3: create-task, assign-task, search-tasks |
```

Endpoints with high fan-in matter most. When `GET api/me/` fails, every journey fails.

### 10.3 The workshop: choose the CUJs

Invite the journey owners, someone from product, and someone who handles support. Allow 60 to 90 minutes, and bring the report.

1. **For each journey, answer three questions:**
   - If this broke for an hour at the busiest time, what would happen? Users are blocked (3), users are degraded but have a workaround (2), or users are mildly annoyed (1).
   - How many users does it reach? Use the traffic column.
   - Does money, data integrity, or trust depend on it? Yes (2) or no (0).
2. **Add up the scores, then argue about the top of the list** rather than accepting it. The score is there to start the conversation, not to settle it.
3. **Choose 3 to 5 tier-1 CUJs, and a few tier-2 ones.** More than five tier-1 journeys means nothing is really critical.
4. **Record each decision in the journey's frontmatter,** in the same pull request as its SLO file (§10.5):
   ```yaml
   cuj:
     tier: 1
     why: the product's core action; support tickets spike within minutes of an outage
     decided: 2027-01-12
   ```

### 10.4 Define the SLIs from the map

Each CUJ gets up to three kinds of SLI. Every one of them is defined in terms of the map.

**Request SLIs** cover the CUJ's endpoints, measured where Django serves them:

- **Availability:** the share of requests that did not fail on the server (a status below 500).
- **Latency:** the share of requests faster than a threshold.

To measure them:

- Instrument Django with OpenTelemetry's Django instrumentation and **set `OTEL_SEMCONV_STABILITY_OPT_IN=http`**. That setting puts the route template in `http.route` on the `http.server.request.duration` histogram, which is measured in seconds. Without it, the instrumentation's default mode emits the older `http.server.duration` metric, in milliseconds, with the route in `http.target` (Appendix B).
- Combine `http.route` with `http.request.method` and you have the map's endpoint ID.
- With the usual translation into Prometheus names, the metric is `http_server_request_duration_seconds` and the labels are `http_route`, `http_request_method`, and `http_response_status_code`. Check how your metrics backend translates names.

**A journey SLI** comes from running the CUJ's happy sub-feature in production on a schedule, as a synthetic probe. The SLI is the share of runs that succeed. It uses the same Playwright test as CI, so CI and production agree on what "works" means.

- Only sub-features marked `prod_safe: true` are probed. Mark one only when it uses a dedicated synthetic account, cleans up after itself, and sends no real email or payment.
- Probe requests reach the request SLIs too. Either add a header that lets your metrics exclude them, or accept them and say so in the SLO.
- Run probes from a scheduler you control, such as a Kubernetes CronJob or a systemd timer, and export one metric per run, such as `journey_probe_runs_total{journey, sub_feature, outcome}`. Hosted CI schedules are best-effort and can be late or skipped, so they are not good enough for SLO data.

**A frontend SLI** is optional. Use `web-vitals` (6.2.3) to report interaction latency (INP) and largest contentful paint (LCP) for each React Router pattern. The CUJ's `entry_points.ui` routes say which patterns count toward it.

CI timings are not SLO data. The verify stack is small, local, and nearly empty. Use CI only to catch relative regressions, such as a journey that suddenly takes twice as long.

### 10.5 SLOs as files, checked in CI

```yaml
# verification/slos/create-task.yaml
journey: create-task
objectives:
  - name: create-task-availability
    sli: availability
    endpoints:
      - 'POST api/projects/<int:project_id>/tasks/'
      - 'GET api/projects/<int:project_id>/tasks/'
      - 'GET api/projects/'
    target: 99.5
    window: 28d
  - name: create-task-latency
    sli: latency
    threshold_seconds: 0.75        # on a histogram bucket boundary
    endpoints:
      - 'POST api/projects/<int:project_id>/tasks/'
    target: 99.0
    window: 28d
  - name: create-task-probe
    sli: synthetic
    sub_feature: create-task-happy
    target: 99.0
    window: 28d
excluded_dependencies:
  - id: 'GET api/me/'
    reason: covered by the sign-in CUJ's SLO; this journey uses the cached value
```

`feature-map slo-check` runs inside `map-check` and fails when:

- a tier-1 journey has no SLO file;
- an SLO names an endpoint or sub-feature that isn't in its journey;
- a synthetic objective points at a sub-feature that isn't `prod_safe`;
- an endpoint in the journey's `entry_points.api` or `depends_on` is neither in an objective nor in `excluded_dependencies` with a reason.

The last rule is what makes the link mechanical. When the journey starts calling a new endpoint, §7.5 forces it into `depends_on`, and then this check forces the SLO to cover it. The SLO can't quietly stop describing the journey.

`feature-map slo-queries` prints the PromQL for each objective from the endpoint IDs. It escapes backslashes for regex routes. For example, the error ratio of the availability objective:

```promql
sum(rate(http_server_request_duration_seconds_count{http_route="api/projects/<int:project_id>/tasks/", http_request_method="POST", http_response_status_code=~"5.."}[5m]))
/
sum(rate(http_server_request_duration_seconds_count{http_route="api/projects/<int:project_id>/tasks/", http_request_method="POST"}[5m]))
```

With several endpoints, the queries sum over all of them. If you run Prometheus, Sloth (v0.16.0) can generate recording rules and burn-rate alerts. Have `slo-queries --format sloth` write a Sloth spec (`version: prometheus/v1`, with `error_query` and `total_query` for each objective).

### 10.6 Setting the targets

- **Start from what you measure.** Take four weeks of data, and set the first target a little below the measured level. Tighten it later, when there is a reason to. A target the service already misses is only a source of alerts.
- **Do the dependency arithmetic.** A journey that needs three endpoints in a row, each 99.9% available with independent failures, can reach at most about 99.7% (0.999³). A 99.9% journey target would need each endpoint near 99.97%. The fan-in table shows which shared endpoints need the strictest targets.
- **Choose latency thresholds that sit on a bucket boundary** of the exported histogram. Otherwise the SLI interpolates between buckets.
- **Write the error-budget policy next to the SLOs,** and agree on it in the workshop. The budget is the share of the window allowed to fail: 0.5% of 28 days is about 3 hours 22 minutes. Template:

  > When `create-task` has used its 28-day error budget, the tasks team pauses feature work on the journey's endpoints. It works on reliability until the budget recovers, except for security fixes. When a single incident uses more than 20% of the budget, the team writes a postmortem.

### 10.7 The one-page summary for each CUJ

`feature-map report --cuj create-task` writes the page that the SLO review discusses:

- the journey's summary and owner;
- its entry points and dependencies, with fan-in;
- its sub-features, which show what users see when it fails;
- its SLIs, with current values from production;
- its objectives and error-budget policy;
- links to the latest CI evidence and the latest probe runs.

---

## 11. The checks at a glance

| Check | Runs in | Catches | Fix |
| --- | --- | --- | --- |
| Schema and index (`check` 1, 2, 7) | map-check | a malformed or misnamed journey file; a stale index | edit the file; run `feature-map index` |
| Surface coverage (`check` 3, 4) | map-check | a new endpoint or page not on the map | add it to a journey, or to the ignore list with a reason |
| Dead references (`check` 5) | map-check | the map names something that was removed or renamed | update the journey |
| Pending only shrinks (`check` 6) | map-check | new surface parked in `pending.yaml` | map it instead |
| Tests match the map (`check` 8) | map-check | a sub-feature with no test; a test with no sub-feature | write the test, or fix the tag |
| Journeys pass (`check-run` 1) | journeys | the feature is broken, or the test is | read the trace; fix the app or the test, never weaken the journey |
| Evidence (`check-run` 2) | journeys | a test that proves nothing a person can inspect | call `proof`, with a read-back when data changes |
| Observed equals declared (`check-run` 3, 4) | journeys | a journey's real dependencies drifted from its file; a call to a URL that doesn't exist | update `depends_on`, or fix the call |
| Entry pages visited (`check-run` 5) | journeys | a declared entry point that no test uses | drive it, or remove it from the journey |
| API entry points driven directly (`check-run` 7) | journeys | an API entry point that only a page ever called | add a test that calls it with `api` |
| Inventory agrees with Django (`check-run` 6) | journeys | the inventory builds route strings differently from Django | fix `_join` in `feature_inventory` |
| Exercised coverage (§8.2) | journeys | mapped surface that no test touches | add a sub-feature that reaches it |
| SLO coverage (`slo-check`) | map-check | a CUJ whose SLO no longer covers what it depends on | add the endpoint to an objective, or exclude it with a reason |

---

## 12. Mistakes newcomers make

- **Mapping endpoints instead of journeys.** Fifty files named after URLs are an inventory, not a map. Start from what a user is trying to do.
- **Retrying until the build is green.** A test that needs a retry is reporting a real problem: shared data, a fixed sleep, or a race in the app.
- **Taking a shortcut through the back door.** Setting state directly or calling a test-only endpoint skips the path users take. Seeding preconditions is fine. The step being proved must go the way a user goes.
- **Asserting only the last screen.** Prove the action, the resulting state, and, when data changed, what was stored.
- **Changing seed data in a test.** Another test will depend on it. Create your own data and give it a unique name.
- **Naming data after the test alone.** `testInfo.testId` is the same on every run, and the stack keeps its rows until `verify down`, so the second run finds two rows. Use `uniqueName`.
- **Asserting that something is absent before the page has loaded.** The assertion passes at once and proves nothing.
- **Loosening a journey until it passes.** A journey the app fails is a finding. Write it down and fix the app.
- **Treating `ignore.yaml` as a dumping ground.** Each entry needs a reason someone else can check, and a reviewer from CODEOWNERS.
- **Driving a shared development server.** The doctor exists to stop this. Run it first.
- **Reading SLO data from CI.** The verify stack is small and empty, and its timings say nothing about production.

---

## 13. Later extensions

These are out of scope for this guide. Each builds on the map:

- **Property-based exploration of the React app with Bombadil** (0.8.1, pre-1.0). This is the tool from the talk. It explores any page with a DOM, and checks properties written in TypeScript with the operators `always`, `eventually`, and `next`. It can reuse the journeys' role-based locators. Run it nightly, and turn each failure into a journey test with a fixed path.
- **Property-based testing of the API with Schemathesis** (4.35.0), aimed at the endpoints in each journey's `entry_points.api`. Use a fixed seed in CI, and random seeds nightly.
- **Model conformance for journeys with state machines.** For a journey built around a state machine, such as an order's lifecycle, write a small TLA+ model. A journey's sub-feature paths become paths in that model. CI would then check three things mechanically: the code's transition table equals the model's state graph, every edge of the model can be replayed against the code, and every transition the code makes during the journeys is an edge in the model.
- **Running only affected journeys.** Map changed files to endpoints and pages, and those to journeys, then run only the matching tags in pull requests, with everything running on `main`.
- **Visual comparison** of the proof screenshots against approved baselines, for journeys where appearance is part of what "works" means.

---

## Appendix A: Sources

- **The talk:** Lauren Tan, *All Code Is Slop (Except Mine)*, AI Engineer Code Summit, published 2026-11-14. The quotations above come from its captions, with the timestamps shown. The feature-map slide is at 10:36, the verification pyramid at 2:02, and "don't automate a bad loop" at 15:32.
- **pstack** ([github.com/cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack), MIT), read at commit `ab87fbc` on 2026-12-06:
  - `skills/create-verification-skill/` (the four-section entry contract and its proof standards)
  - `skills/maintain-verification-skill/` (the audit loop that this guide's CI checks replace)
  - `docs/guide/06-verify-and-ship.md`
  - `docs/harness/claude-code.md`
- **Bombadil:** [github.com/antithesishq/bombadil](https://github.com/antithesishq/bombadil), manual chapters 1 and 3.
- **Playwright CLI:** [github.com/microsoft/playwright-cli](https://github.com/microsoft/playwright-cli), from its `--help` output at 0.1.25.

## Appendix B: Facts measured for this guide

Each of these was run on 2026-12-06, or on 2026-12-07 where the row says so, not taken from documentation:

| Fact | How it was checked |
| --- | --- |
| The inventory's joined route strings equal `resolver_match.route` | Django 5.2.20, DRF 3.18.3, Python 3.14: `resolve()` on seven URLs covering `path`, nested `include()`, `DefaultRouter`, format suffixes, and `re_path` |
| `SimpleRouter(use_regex_path=False)` gives path-style IDs such as `api/projects/<int:project_id>/tasks/<str:pk>/`, with no format-suffix routes | the same harness |
| Method detection works for viewsets (`actions`), APIViews (`cls`), and function views (`*`) | the same harness: `['GET', 'POST']`, `['DELETE', 'GET']`, `['GET', 'PATCH']`, `['*']` |
| `framenavigated` fires on `history.pushState`, and React Router 8.5.3's `matchPath` runs in Node and matches the recorded paths | Playwright 1.65.2 with headless Chromium |
| `--list --reporter=json` reports every test's tags without running it. `describe`-level tags are inherited, and the `@` is dropped | Playwright 1.65.2 |
| `--grep '@tag(?=\s\|$)'` selects one tag, not longer tags that share its prefix | Playwright 1.65.2 |
| `failOnFlakyTests`, tag options, `ariaSnapshot`, and `testInfo.attach` exist in the config and API types | `playwright/types/test.d.ts` at 1.65.2 |
| Route objects keep `path`, `element`, `Component`, `lazy`, `children`, and `index` | `react-router` 8.5.3 type declarations |
| OpenTelemetry sets `http.route` to `resolver_match.route`, on spans and on duration-metric attributes | `opentelemetry-instrumentation-django` 0.67b1 source |
| Without `OTEL_SEMCONV_STABILITY_OPT_IN`, HTTP metrics use the old conventions, with the route in `http.target`. With `http`, they use `http.route` | `opentelemetry-instrumentation` 0.67b1, `_semconv.py` |
| `playwright-cli` has sessions, snapshots, video, tracing, network listing, and action recording, and installs agent skills. Its `click` and `fill` accept a snapshot reference or a Playwright locator such as `getByRole('button', { name: 'Submit' })` | `playwright-cli --help`, 0.1.25. The locator form was read on 2026-12-07 from `click --help` and the bundled skill file |
| One headless Chromium can serve a CLI whose commands are separate processes. Started with a remote-debugging port, it outlives the command that started it. A later process attaches with `connectOverCDP` and finds the same page and cookies, clicks by `getByRole`, and reads each response's `X-Route` header. `browser.close()` after `connectOverCDP` only detaches, so the browser and page stay | 2026-12-07, Playwright 1.65.2 and its Chromium build 1255: two Node processes against a local server that set a session cookie and an `X-Route` header |
| `testInfo.testId` is the same on every run of a test, so a name built from it alone collides with the previous run's rows | 2026-12-07, Playwright 1.65.2: the same test run twice printed the same ID |
| `--grep` does not filter dependency projects, so `verify journey <id>` still runs the `setup` sign-ins | 2026-12-07, Playwright 1.65.2 |
| `--reporter=json` on the command line writes to stdout, even when the config gives the JSON reporter an `outputFile` | 2026-12-07, Playwright 1.65.2: `artifacts/results.json` was not written |
| The `request` fixture sends the cookies from `test.use({ storageState })` and resolves paths against `baseURL`, and `request.storageState()` returns the cookies that `api` reads the CSRF token from | 2026-12-07, Playwright 1.65.2, against a local server that echoed the request |
| `docker compose ps`, `exec`, `logs`, and `down` run with `GIT_SHA` unset, despite `${GIT_SHA:?}` in the file, so the fixtures and `verify down` don't need to set it | 2026-12-07, Docker Compose 5.8.0 |

## Appendix C: Versions checked on 2026-12-06

**The rule:** use the newest LTS line where a project has one, and otherwise the latest stable release. Take the latest patch of each line when you build, and pin it by version or digest. Support lines and dates come from endoflife.date. Versions come from npm, PyPI, and GitHub, all read on 2026-12-06. The app's own versions (React, Django, PostgreSQL, and so on) belong to the app. This guide's Django code was checked on the Django and DRF versions below.

### Exceptions

| Component | Uses | Newest available | Why |
| --- | --- | --- | --- |
| Python | 3.14.10 | 3.15.2 (2026-10-09) | Django 5.2 LTS (5.2.20) declares Python 3.10 to 3.14. Django 6.1 supports 3.15 but is not an LTS release. 3.14 is supported until 2030-10. |
| PostgreSQL (verify stack) | the same major version as production; 18.7 in the examples | 19.0 (2026-11-19) | The verify stack must behave like production, and a newer database in CI could hide or invent differences. 18 is supported until 2030-11-14. PostgreSQL has no LTS line. |
| OpenTelemetry Django instrumentation | 0.67b1 | the same | The Python contrib instrumentations are published only as betas, with no stable line. The SDK and exporter they run on are stable (1.46.1). |
| Playwright CLI | 0.1.25 | the same | Below 1.0, so pin it exactly and read its changelog before upgrading. No gate depends on it, and the app's own CLI (§5.4) covers everyday driving. |
| Bombadil (later extension) | 0.8.1 | the same | Below 1.0. |

### All components

| Component | Version | Support line | Note |
| --- | --- | --- | --- |
| Node.js | 26.14.0 | **LTS**, active until 2027-10-27, maintained until 2029-04-30 | Build, tools, and tests only. 24 is the previous LTS line. |
| TypeScript | 7.0.2 | No LTS | `tsc` with `strict` on, for `tools/` and the type check of `journeys/` |
| Playwright (`@playwright/test`) | 1.65.2 | No LTS | Install the browser with `npx playwright install --with-deps chromium`. The `taskboard` CLI uses the same version as a library |
| `yaml` | 2.9.1 | — | Reads frontmatter |
| `zod` | 4.6.7 | — | The journey schema |
| `react-router` | the frontend's exact version; checked on 8.5.3 | — | Supplies `matchRoutes` to `check-run` |
| Django | 5.2.20 | **LTS**, until 2028-04-30 | 6.1.4 is newer but not LTS |
| Django REST framework | 3.18.3 | No LTS | Declares Django 5.2, 6.0, and 6.1 |
| uv | 0.13.13 | No LTS | `uv sync --frozen` in CI |
| Docker Engine | 29.10.1 | No LTS | |
| Docker Compose | 5.8.1 | No LTS | `up --wait` relies on the healthchecks |
| Caddy | 2.11.9 | No LTS | Only for the frontend image sketch in §5.1 |
| Mailpit | 1.34.1 | No LTS | Only if the app sends email |
| GitHub Actions | `actions/checkout@v7` (7.0.1), `actions/setup-node@v7` (7.2.0), `astral-sh/setup-uv@v10` (10.4.2), `actions/upload-artifact@v7` (7.0.2) | — | Pin to the major version, or to a commit SHA for stricter supply-chain control |
| OpenTelemetry SDK and OTLP exporter | 1.46.1 | Stable | §10 |
| `web-vitals` | 6.2.3 | — | Optional, §10.4 |
| Sloth | 0.16.0 | — | Optional, §10.5 |
| Schemathesis | 4.35.0 | — | Later extension |
| Hypothesis | 6.170.29 | — | Later extension, with Schemathesis |

## Appendix D: Templates

### D.1 A new journey file

```markdown
---
id: <journey-id>
title: <What the user does, in their words>
owner: <team>
actors: [<seed users>]
entry_points:
  ui:
    - route: <pattern from paths.json>
      how: <one line a user would understand>
  api: []
  other: []
depends_on: []
sub_features:
  - id: <journey-id>-happy
    kind: happy
    changes_data: <true|false>
    proves: <the observable end state>
  - id: <journey-id>-<failure>
    kind: failure
    changes_data: false
    proves: <what the user sees, and that nothing changed>
side_effects: []
---
# <title>

<One paragraph: what the user achieves.>

## How users get here

- <Each way in, as the user would describe it.>

## Gotchas

- <Anything that can waste or invalidate a run.>
```

### D.2 A new spec

```ts
import { test, expect, uniqueName } from './support/fixtures';

test.describe('<journey-id>', { tag: '@journey:<journey-id>' }, () => {
  test.use({ storageState: '.auth/<user>.json' });

  test('<what happens, in plain words>', { tag: '@<journey-id>-happy' }, async ({ page, api, proof }, testInfo) => {
    // Name any data you create with uniqueName(testInfo, '<label>').
    // Act the way a user does: getByRole, getByLabel, getByText. Call API entry points with api().
    // Assert all of the outcome named in `proves`.
    // Call proof('<name>', { model, where }) at the end state; pass a read-back when data changes.
  });
});
```

### D.3 The project skill skeleton

```markdown
---
name: verify-taskboard
description: Start Taskboard's verify stack, find the journeys a change touches in the feature map, run them, and attach the evidence. Use before opening any pull request that changes the frontend or the API.
---

# Verify Taskboard

Work from `verification/`. Use your own VERIFY_PROJECT and VERIFY_PORT. Never drive a stack you did not start.

1. **Launch:** `npm run verify -- up`
2. **Doctor:** `npm run verify -- doctor --json`. Run it again after any surprise.
3. **Find the journeys:** read `features/README.md`, then each journey whose `entry_points` or `depends_on` names an endpoint or page you changed.
4. **Run them:** `npm run verify -- journey <id>`. When no test covers the behavior yet, explore with `taskboard` (`sign-in`, `snapshot`, `aria-click`, `aria-fill`, each with `--json` and `--show-header X-Route`).
5. **When map-check reports unmapped surface:** add it to the right journey, with a sub-feature and a tagged test. Never add it to `pending.yaml`.
6. **Evidence:** in the pull request description, list the journeys you ran and link the `journey-evidence` artifact.
7. **Clean up:** `npm run verify -- down`. Evidence in `artifacts/` stays.
```

### D.4 The CUJ workshop scoring sheet

| Journey | Broken for an hour (1–3) | Users reached (traffic) | Money, data, or trust (0/2) | Total | Tier | Why |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |
