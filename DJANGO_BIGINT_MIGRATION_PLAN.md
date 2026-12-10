# Files Over 2 GB: Django Int-to-BigInt Migration Tutorial Plan

## 1. Goal and scope

Build an iximiuz Labs **tutorial** in which a learner fixes a real production bug without downtime. Filedrop is a Django + PostgreSQL + React file upload app. The client works out each file's size and sends it, and the server stores that number in an `IntegerField` without checking it. PostgreSQL stores an `IntegerField` as a signed 32-bit `integer`. The client squeezes the number into the same 32 bits before sending it, as the Kotlin mobile app this tutorial is modelled on did with `Int`. A 3 GiB upload is therefore stored as −1,073,741,824 bytes, and Filedrop's UI shows it as **−1.00 GiB**. The learner moves the size to a new `size_bytes` API field and `bigint` column with the expand/contract (parallel change) method, while simulated users keep uploading. At the end, every file shows its true size, the old field and column are gone, and no request failed during any step.

The learner path follows the six steps the user asked for, in this order:

1. Add a nullable `size_bytes bigint` column (expand).
2. Accept `size_bytes` in the API and write it to the new column (backend dual writes). A request without it leaves NULL.
3. Send both `size` and `size_bytes` from the React client (frontend dual writes). There is no feature flag: deploying the server first makes this safe.
4. Backfill the old rows in batches, then repair the rows whose old value was wrong.
5. Switch reads to the new column, first on the server and then in the client.
6. Remove the old field and column (contract), after confirming the switch worked.

Two sections come before them. The first reproduces the bug in the UI with two test files on the VM. The second rehearses the "one-line fix" (`ALTER COLUMN ... TYPE bigint`), so that the learner sees the outage it causes before they learn the safe method. Section 4.9 lists the extra learner aids added on top of the six steps.

**Format: `kind: tutorial`, from the start.** The 15million project began as a challenge and was converted, because "every task passed by copying the given commands" (`/home/adam/projects/15million/LEDGER.md`). This lesson has to give exact migrations and code, so a tutorial is the right format. Copy the 15million tutorial's conventions:

- numbered `##` steps, each with a short "predict" prompt before an experiment
- starter code with `TODO (step N)` comments, shown inline before the replacement code
- every command by absolute path or from a fixed directory, and JSON piped through `jq`
- expected output from a real run in `text` blocks, labelled as coming from the test VM
- one `::simple-task` per observable result, backed by a Python grader that writes a one-line hint file for `hintcheck:`
- `::remark-box` for caveats and `::hint-box` for recovery
- a closing "What the numbers show" table built from measured values
- narrow `sudo` rules for privileged lab commands
- a harness that walks the tutorial in a fresh session
- `publish.sh` with versioned image tags
- `LEDGER.md` as the handoff file

**Out of scope.** These are left out, and remarks explain where they would change the procedure:

- Object storage such as S3. Django's local file storage stands in for it, through the same storage API.
- Authentication. A request header names the user instead.
- Multiple VMs, replicas, and mobile clients.

The tutorial does not claim throughput figures. The simulated traffic exists to make locks, errors, wrong sizes, and stale clients visible, not to benchmark the stack.

## 2. Source facts and feasibility budget

| Fact | How the tutorial uses it |
|---|---|
| Django `IntegerField` maps to PostgreSQL `integer` (4 bytes, −2,147,483,648 to 2,147,483,647). PostgreSQL never wraps: a larger value fails with `integer out of range` (SQLSTATE 22003). It has no unsigned types. | The negative sizes cannot come from the database. Section 1 shows two failure modes. A value the client has already wrapped is stored without any error. An unwrapped 3 GiB value sent with `curl` gets a 500. |
| Kotlin's `Int` is 32 bits, and it is the type Kotlin infers for whole-number literals, so a size counter overflows silently. TypeScript has no such type. A `number` is a 64-bit float, exact up to 2^53 − 1 (about 8 PiB), so `file.size` is always right. JavaScript wraps at 32 bits only when told to: through bitwise operators, `Int32Array`, or `DataView.setInt32`. `x \| 0` is a common shorthand for "make it an integer", and it wraps: `3221225472 \| 0` is −1,073,741,824, and `5368709120 \| 0` is +1,073,741,824. | The starter client sends `size: file.size \| 0`. It is one explicit line, and the tutorial says plainly that it stands in for the mobile app's `Int`. Files from 2 to 4 GiB come out negative, which the UI shows. Files from 4 to 6 GiB come out positive and wrong, and nothing on screen reveals it. A user-input task asks for the value a 5 GiB file gets. |
| The server stores the size the client declares and never compares it with the bytes it stored. Django's storage API gives the true size with `default_storage.size(name)`. That is `os.stat` with local storage, and a `HEAD` request with django-storages on S3. | The database trusts the client, and that is how wrong sizes got in. The stored files are the source of truth for the repair in step 6. |
| `ALTER COLUMN ... TYPE bigint` rewrites the table and all its indexes while holding an `ACCESS EXCLUSIVE` lock. `integer` and `bigint` have different on-disk widths. | Step 2 runs Django's generated SQL in a rolled-back transaction on a 5-million-row table, and the learner watches the Traffic tab stall. The section also points out that the rewrite would not fix the bug: the client still wraps the value. |
| `ADD COLUMN ... bigint NULL` without a default changes only the catalog. It still needs `ACCESS EXCLUSIVE` for an instant. That request waits in the lock queue behind any open transaction that touched the table, and every later query then waits behind it. | Step 3 adds the column. The lock-queue demo leaves a transaction open, without committing, in a second terminal. `lock_timeout=5s`, set by the deploy script, turns a possible outage into a 5-second, retryable failure. |
| `QuerySet.update()` does not call `Model.save()` or send signals. | Step 4: the dual writes must cover the `.update()` in `complete_upload()`, not only the `create()` in `register_upload()`. |
| An `UPDATE` writes a new row version, so a backfill leaves dead tuples. A HOT update is possible only when no indexed column changes and the page has free space. A backfill copies whatever the old column holds, wrong values included. | Step 6 batches by primary-key range with a single-statement `UPDATE ... SET size_bytes = size`. The learner then finds that it copied the wrapped values too, and repairs every row since the upload limit was raised by comparing it with its stored file. They then look at `pg_stat_user_tables` and run `VACUUM (ANALYZE)`. |
| `CREATE INDEX CONCURRENTLY` takes `SHARE UPDATE EXCLUSIVE` (reads and writes continue). It cannot run inside a transaction, and a failure leaves an `INVALID` index. | Step 7 changes Django's `AddIndex` to `AddIndexConcurrently` with `atomic = False`. A hint covers dropping and rebuilding an invalid index. |
| **PostgreSQL 18** can add a not-null constraint as `NOT VALID`. `VALIDATE CONSTRAINT` scans under `SHARE UPDATE EXCLUSIVE` only. A plain `SET NOT NULL` scans the whole table under `ACCESS EXCLUSIVE`. (Checked in the PG 18 release notes and `ALTER TABLE` docs on 2026-12-10.) | Step 7 makes `size_bytes` `NOT NULL` with `ADD CONSTRAINT ... NOT NULL size_bytes NOT VALID`, then `VALIDATE CONSTRAINT`, in a non-atomic migration. A remark shows the `CHECK (... IS NOT NULL) NOT VALID` method for PostgreSQL 12–17. |
| `DROP NOT NULL` and `DROP COLUMN` change only the catalog. Django's ORM names every model column explicitly in `SELECT` and `INSERT`. | Step 8 first removes `size` from Django's state only (`SeparateDatabaseAndState`), while the column stays nullable. A later migration drops the column. Code still running from the old release never asks for a column that has gone. |
| Changing the type or range of a published API field breaks typed clients. A Kotlin client decodes `size` into an `Int`, as the mobile app in the original incident did. Adding a field breaks nothing. | The API gets the same parallel change as the column: the old `size` (32-bit) and a new `size_bytes` (64-bit). That is why the React client has its own dual-write step. |
| Browser tabs keep running the JavaScript they loaded. A new frontend deploy reaches a user only when they reload. | Simulated "tabs" stay on old client versions until they reload. The app records which client versions still call it and which fields they send. The learner reads that before the backfill and before removing `size`. |
| Without a flag, the deploy is the release. That is safe when every change works with every version still running. For an expand change, the server accepts a field before any client sends it. For a contract change, clients stop reading a field before the server stops sending it. | The tutorial uses deploy order instead of feature flags, as the user chose. A frontend rollback redeploys the previous build (`deploy.sh frontend --previous`). |

**Table size.** Seed **5,000,000 rows**, then adjust the count by measurement in Phase A. The naive rewrite should hold its lock for **at least 10 seconds**. The throttled backfill should finish in **3 minutes or less** on the target VM, and the repair in **1 minute or less**. If one count cannot meet every goal, favour the short backfill and report the lock time that was actually measured.

**Time budget.** Target about 60 minutes of hands-on time; most learners will likely be faster. The user chose not to design around free-tier session limits for now, so the target VM stays at 4 vCPU / 8 GiB. Every step must still be reachable from a fresh session through `checkpoint.sh` (§5.5), so a learner whose session ends can continue. The two waits for stale tabs (up to 5 minutes each, after steps 5 and 7) overlap with reading.

| Section | Hands-on estimate (to be measured) |
|---|---:|
| 1 Reproduce in the UI | 5 min |
| 2 Rehearse the naive ALTER | 5 min |
| 3 Expand + lock queue | 7 min |
| 4 Backend dual writes | 8 min |
| 5 Frontend dual writes | 7 min |
| 6 Backfill + repair | 10 min |
| 7 Switch reads | 10 min |
| 8 Contract | 8 min |

## 3. Tutorial design

### 3.1 Story

The tutorial opens with a support ticket: *"I uploaded a 3 GB video and Filedrop says it's −1 GB. My storage meter went down when I uploaded it."* Filedrop raised its upload limit from 2 GiB to 5 TiB at `LIMIT_RAISED_AT`, three days before the seeded data ends. The learner's repository contains that commit: a one-line change to `uploads/limits.py`. The 32-bit size had always been in the code, and the 2 GiB limit had kept it hidden.

When the learner opens the Filedrop tab, their own "My uploads" list already shows the problem. A 3.25 GiB keynote recording is listed as −768 MiB. A 4.6 GiB database dump is listed as 614 MiB, which looks normal; that row matters in step 6. The Traffic tab shows other users' large uploads being displayed with the wrong size, about once every two seconds.

The learner is the on-call engineer. Each step changes one layer and deploys it while traffic continues. Each step ends with evidence that nothing broke.

### 3.2 Machine topology and tabs

One VM, following the "one playground" preference:

```text
app-01 (4 vCPU, 8 GiB)
  Caddy :80 ── /            -> /srv/filedrop/web/current (React build)
           └─ /api, /healthz -> gunicorn blue :8001 + green :8002 (Django; files in /srv/filedrop/media)
  PostgreSQL 18 (Unix socket)        filedrop-fleet :8081 (simulated users + Traffic dashboard)
```

Tabs:

- **Terminal** on `app-01`
- **Second terminal** on `app-01`, used for the open transaction in step 3 and for watching locks
- **Filedrop**, an `http-port` tab for port 80
- **Traffic**, an `http-port` tab for port 8081

Both `http-port` tabs are `access: private`. They are frames on `labs.iximiuz.com`, so nothing served in them may send `X-Frame-Options: DENY`, and neither Caddy nor the fleet dashboard does. Django's `XFrameOptionsMiddleware` adds that header only to API responses, which the browser fetches rather than frames.

### 3.3 The Filedrop app (starter state)

The learner's copy is a git repository at `/home/laborant/filedrop`. It has two commits: `Filedrop v1` and `Raise the upload limit from 2 GiB to 5 TiB`. The tutorial suggests a commit after each step, and deploys record `git describe --always --dirty`.

**Model** (`uploads/models.py`, migration `0001_initial`):

```python
class Upload(models.Model):
    class Status(models.TextChoices):
        PENDING = "pending"
        COMPLETE = "complete"

    owner = models.CharField(max_length=64, db_index=True)
    name = models.CharField(max_length=255)
    content_type = models.CharField(max_length=100)
    file_key = models.UUIDField(default=uuid.uuid4, unique=True)  # storage name: uploads/<key>
    size = models.IntegerField(db_index=True)  # bytes, as the client declared them
    status = models.CharField(max_length=10, choices=Status, default=Status.PENDING)
    download_count = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    completed_at = models.DateTimeField(null=True)
```

The primary key is Django's default `BigAutoField`. That gives a "Going further" aside: the same overflow hits older apps' `AutoField` keys, and every foreign key that points to them.

**Upload flow.** The client registers the upload with its size, sends the bytes, and then completes the upload with the size again. The server stores the bytes in `default_storage`, which is `FileSystemStorage` at `/srv/filedrop/media`. It never compares their length with the declared size. The register call needs the size to check the user's quota before any bytes arrive, which is why the server takes the client's word for it.

**API** (Django REST Framework, plain `Serializer` classes):

| Endpoint | Purpose | Touches `size` |
|---|---|---|
| `GET /api/config` | `{max_upload_bytes, quota_bytes}`; the client reads it on load | — |
| `POST /api/uploads/` | register `{name, content_type, size}`; returns the upload | **write 1:** `services.register_upload()` uses `Upload.objects.create(size=...)` |
| `PUT /api/uploads/<id>/content` | streams the body into storage | — |
| `POST /api/uploads/<id>/complete` | `{size}`; marks the upload complete | **write 2:** `services.complete_upload()` uses `.update(size=..., status=...)` |
| `GET /api/uploads/?owner=me` | "My uploads", newest first | **read:** serializer output |
| `GET /api/uploads/?ordering=-size&limit=20` | "Largest files", which uses the `size` index | **read:** `order_by("-size")`, plus serializer output |
| `POST /api/uploads/<id>/download` | increments `download_count` with `F()` | — (but it updates recent rows while the backfill runs) |
| `GET /api/stats?owner=me` | the storage meter: count, `Sum("size")`, `Max("size")` | **read:** aggregates |
| `GET /api/internal/client-usage?minutes=N` | per client version: requests, and how many registrations and completions sent `size` and/or `size_bytes` | — |
| `GET /healthz` | process and database check for Caddy | — |

`X-Filedrop-User` stands in for authentication. The React client sends `laborant`, and the fleet sends `fleet-NN`. `owner=me` resolves to that header's value.

The plain `Serializer` is deliberate. A `ModelSerializer` would copy Django's integer-range validators, so an unwrapped 3 GiB value from `curl` would get a 400 instead of reaching PostgreSQL. A remark explains this.

**Prebuilt support code the learner does not edit** (realistic, and needed by later steps):

- `uploads/telemetry.py`: records, per minute, the client, version, build, synthetic marker, endpoint, `has_size`, and `has_size_bytes` for every register and complete request. It reads the `X-Filedrop-Client: web@<version>+<build>` header and an `X-Filedrop-Synthetic: fleet|grader` marker.
- JSON error logging to the journal, including the client header and synthetic marker.
- `backfill_size_bytes` and `repair_sizes` command skeletons: argument parsing and progress printers, with the loop bodies left as TODOs.
- The `labtools` app, lab-only and labelled as such. `GET /api/lab/vm-files` lists the test files, and `POST /api/lab/uploads/<id>/import` with `{"file": ...}` links a test file into storage as an upload's content, without copying bytes.
- A small `pytest-django` suite (about 5 s) that the tutorial runs before each backend deploy.

**Inventory.** Section 1 has the learner list every read and write of the size with `rg -n '\bsize\b' uploads/ frontend/src/`. The tutorial prints that output and turns it into a table:

- two server writers: `create()` and `.update()`
- four server readers: the serializer, the ordering, the stats, and the admin `list_display`
- one client writer: `sizeFields()`
- three client readers: the two lists and the storage meter

Later steps refer back to this table.

**Frontend** (`frontend/`, React 19 + TypeScript `strict` + Vite):

- `src/api.ts`:
  - `getConfig`
  - `sizeFields(file)`, the one place the client builds the size fields; both register and complete use it
  - `registerUpload` and `completeUpload`
  - `uploadContent`, an XHR `PUT` so it can report progress
  - `importVmFile`, `listUploads`, and `getStats`

  The starter `sizeFields()` is `return { size: file.size | 0 };`, with the comment `// the API's size is a 32-bit integer`. All requests send `X-Filedrop-Client` and `X-Filedrop-User`.
- `src/types.ts`: `Upload`, `SizeFields`, `Config`, and `FileLike` (`Pick<File, "name" | "size" | "type">`, so that picked files and VM files share the code).
- `src/version.ts`: `export const CLIENT_VERSION = 1`.
- `components/UploadPanel.tsx`: a file picker for small files from the learner's computer, and an **Upload from this VM** list of the test files, each with an Upload button.
- `components/MyUploads.tsx`, `components/LargestFiles.tsx`, and `components/StorageMeter.tsx`: these show `formatBytes(upload.size)`. `formatBytes` keeps the sign, so it shows "−1.00 GiB" rather than "NaN". A tooltip shows the exact byte count.
- `vite.config.ts`: a small plugin that writes `dist/version.json` (`{client, version, build}`), where `build` is a hash of the output.

**Test files.** The VM has `/srv/filedrop/test-files/small-1.5GiB.bin` (1,610,612,736 bytes) and `large-3GiB.bin` (3,221,225,472 bytes). `~/test-files` links to that directory. They are sparse files of zeros, made with `truncate` by a oneshot unit at boot, so they cost no disk space and add nothing to the image. Uploading one from the VM panel runs the learner's real client code, including register and complete through `sizeFields()`. Only the bytes take a shortcut: the import endpoint links the file into storage instead of sending 3 GiB through the learner's internet connection. A remark says so.

### 3.4 The fleet (simulated users)

`filedrop-fleet` is a Go service on `127.0.0.1:8081`, following the preference for lean languages in lab services. It plays about 40 browser "tabs" at about 20 requests per second in total. The rate is configurable in `/etc/bigint-lab/fleet.env`.

| Share | Action |
|---:|---|
| 35% | list the largest files |
| 15% | list my uploads and read the storage meter |
| 15% | download a random upload from the last 7 days (an `F()` update on a row the backfill also touches) |
| 25% | upload a small file: register, `PUT` up to 64 KiB, and complete |
| 3% | upload a large file (2.2 to 6 GiB) by importing one of the fleet's own sparse files, then read it back |
| 7% | read the config |

Each tab has a **client version** and behaves like the reference client for that version:

| Version | From | Sends | Reads |
|---|---|---|---|
| `web@1` | starter | `size` (wrapped) | `size` |
| `web@2` | step 5 | `size` (wrapped) and `size_bytes` | `size` |
| `web@3` | step 7 | `size` (wrapped) and `size_bytes` | `size_bytes` |
| `web@4` | step 8 | `size_bytes` | `size_bytes` |

The fleet polls `/version.json` every 5 s. When the deployed version goes up, each tab reloads after a random delay. Most tabs wait 30 s on average. The 10% of tabs that are "long-lived" wait 2 minutes on average, never more than 5 minutes. Old versions therefore drain within the time budget. The tutorial says that real tails last days or weeks, and that mobile apps may never drain without a minimum supported version.

The fleet classifies every response:

- A 2xx is OK, unless the response lacks a field that the tab's version reads. That case is a **contract error**, and so is any 4xx.
- A 5xx, a timeout (10 s client timeout), or a connection error is a **failure**.

After each large upload, the tab reads the upload back and compares the field it displays with the true size. A mismatch counts as a **wrong size shown**.

The fleet keeps per-second metrics for 2 hours:

- counts by class
- p50, p99, and maximum latency by endpoint
- the client-version mix and field usage
- wrong sizes shown, by version

Graders read these metrics from `/var/lib/bigint-lab/fleet/metrics.jsonl`, and the fleet also serves them as `GET /status`.

The **Traffic** dashboard shows requests per second by class, p99 latency, failures, contract errors, the version mix, and wrong sizes shown. It is written in TypeScript, compiled in the build stage, and embedded with `go:embed`. It should make four moments obvious:

- the stall in step 2
- the version mix moving through four versions as tabs reload
- wrong sizes shown falling to zero as `web@3` takes over in step 7
- contract errors, if `size` is removed while `web@2` tabs remain (§4.8)

Follow the `dataviz` skill when building it.

Remarks should call these tabs "other users' browsers". They are **not** the learner's React build, and the graders check the learner's build separately (§5.7).

### 3.5 Deploys and stale clients

**Backend deploy**: `sudo /opt/bigint-lab/toolbox/deploy.sh backend`.

1. Copy the working tree to `/srv/filedrop/releases/<timestamp>`, excluding `.venv` and `frontend`.
2. Run `uv sync --frozen --offline` there.
3. Run `manage.py makemigrations --check --dry-run`, failing the deploy if a model change has no migration.
4. Run `manage.py migrate` with `PGOPTIONS='-c lock_timeout=5s'`. On failure, stop and print "nothing was rolled out".
5. Start the idle color (`filedrop-api@green` or `@blue`) from the new release, and wait for its `/healthz`.
6. Keep a **rollout window** of 10 s, in which the old and new code both serve through Caddy's round robin. This simulates a rolling deploy across instances.
7. Gracefully stop the old color. Record the deploy in `/var/lib/bigint-lab/deploys.jsonl` with its start, migrate, and finish times, the applied migrations, the release, the result, and any error.

Migrations always run before any new code serves, and old code keeps serving with the new schema during the window. That ordering is the compatibility rule the whole tutorial teaches.

**Frontend deploy.** The learner runs `npm --prefix /home/laborant/filedrop/frontend run build` (`tsc -b && vite build`), then `sudo /opt/bigint-lab/toolbox/deploy.sh frontend`. The script copies `dist/` to `/srv/filedrop/web/<build>` and switches `current` to it.

- Old builds stay on disk, so open tabs can still load their lazy chunks. A remark explains the `ChunkLoadError` that happens otherwise.
- `sudo deploy.sh frontend --previous` switches `current` back to the previous build. That is the frontend rollback.
- Caddy serves `index.html` and `version.json` with `no-cache`, and `/assets/*` as immutable.

**No feature flags** (the user's decision). The order of deploys keeps each step safe:

- **Expand, server first.** The server accepts and stores `size_bytes` (step 4) before any client sends it (step 5).
- **Contract, client first.** Clients stop reading `size` (step 7) and stop sending it (step 8) before the server stops returning and accepting it.

The client-usage endpoint and the Traffic tab's version mix show when old tabs have gone. A remark covers when a flag is still worth having: for risky behaviour, a percentage rollout, or mobile apps that cannot be redeployed.

### 3.6 Paths and privileges

- `/opt/bigint-lab` holds the read-only lab files (toolbox, tasks, SQL helpers, solutions, fleet), and `~/bigint-lab` links to it.
- The learner's repository is `/home/laborant/filedrop`.
- State lives in `/var/lib/bigint-lab/` (deploys, fleet metrics, hints, seed fingerprint, archive).
- Releases live in `/srv/filedrop/releases` and `/srv/filedrop/web`.
- Uploaded files live in `/srv/filedrop/media`, owned by the API's service user.
- Test files live in `/srv/filedrop/test-files`, read-only, and `~/test-files` links to it.
- Database roles:
  - `filedrop` owns the schema. The API, migrations, and the learner's shell use it, through `~/.pg_service.conf` (`psql service=filedrop`) and `~/.pgpass`.
  - `grader` has `pg_read_all_data`, `pg_read_all_stats`, and `pg_monitor`. Root maps to it through `pg_ident.conf`.
- Following 15million, the image removes `laborant`'s general sudo. The sudoers file allows only:
  - `deploy.sh backend|frontend` and `deploy.sh frontend --previous`
  - `checkpoint.sh <0-8>`
  - `reset.sh`

  `laborant` joins `systemd-journal`, to read the API and fleet logs, and `adm`, to read `/var/log/postgresql/*.log`. Management commands that read storage (`repair_sizes`) run as `laborant`, who has read access to `/srv/filedrop/media`.

### 3.7 Versions

These follow the version preference (the newest LTS line where one exists, otherwise the latest stable release), checked 2026-12-10 against endoflife.date, PyPI, npm, and GitHub.

| Component | Version | Notes |
|---|---|---|
| Rootfs base | `ghcr.io/iximiuz/labs/rootfs:ubuntu-26-04` (Ubuntu 26.04.1 LTS) | Tag exists. 15million used `ubuntu-24-04`. |
| PostgreSQL | **18.7** (PGDG apt) | 19.0 came out 2026-11-19. The user chose to stay on 18 until 19.1 or later, which is not out yet. Step 7 relies on PG 18's `NOT NULL ... NOT VALID`. |
| Django | **5.2.20 LTS** | Newest LTS; 6.1.4 is the newest release. The next LTS is 6.2, expected April 2027. |
| Python | **3.14.11** (uv-managed) | **Exception:** 3.15.3 is the latest, but Django 5.2 supports only 3.10–3.14. |
| Django REST Framework | 3.18.3 | Declares Django 5.2 and Python 3.14. |
| psycopg | 3.3.10 (`psycopg[binary]`) | libpq reads `PGOPTIONS`, which `deploy.sh` uses for `lock_timeout`; confirm in Phase A. |
| gunicorn | 27.0.1 | Declares `>=3.10`, but its classifiers stop at 3.13; confirm it runs on 3.14 in Phase A. |
| pytest / pytest-django | 9.2.0 / 4.14.0 | |
| uv | 0.13.13 | The app is a uv project with a committed `uv.lock`. Deploys use `uv sync --frozen --offline` from a cache filled at build time. |
| Node.js | **26.15.0 LTS** | **Exception to "Node in the build stage only":** the learner edits and rebuilds the React client on the VM. `node_modules` and the npm cache are filled when the image is built. |
| React / react-dom | 19.3.1 | |
| Vite / @vitejs/plugin-react | 8.4.2 / 6.3.1 | |
| TypeScript | 7.0.2 | Native compiler. Confirm `tsc -b` with Vite 8 in Phase A. If it fails, fall back to the newest 6.x and record why. |
| Go | 1.27.5 | Fleet and dashboard host. |
| Caddy | 2.11.9 | No LTS line. |

### 3.8 Repository layout

The local project lives at `~/projects/bigint-migration`, with the same shape as 15million:

```text
bigint-migration/
├── README.md, LEDGER.md, AGENTS.md          # labctl skills block, as in 15million
├── app/                                     # Filedrop starter; becomes /home/laborant/filedrop (git init at build)
│   ├── pyproject.toml, uv.lock, manage.py
│   ├── filedrop/                            # settings, urls, wsgi, JSON logging, storage settings
│   ├── uploads/                             # models, serializers, services, limits, views, admin,
│   │                                        # telemetry, migrations/0001, management/commands, tests/
│   ├── labtools/                            # lab-only: VM file list and import
│   └── frontend/                            # package.json, package-lock.json, tsconfig, vite.config.ts, src/
├── solutions/step-NN/                       # reference end state per step: patch + post-step commands
├── fleet/                                   # Go module + dashboard/ (TypeScript, compiled, embedded)
├── toolbox/                                 # deploy.sh, checkpoint.sh, reset.sh, integrity.sh, make-files.py
├── sql/                                     # blocking.sql, drift.sql, table-stats.sql
├── tasks/                                   # grading.py, pg.py, fleetwin.py, verify_*.py, wait_ready.sh
├── harness/                                 # tutorial_walkthrough.sh, apply_step.sh, negative_demos.sh,
│                                            # measure.sh, remote_image_test.sh, reports/
├── playground/iximiuz/                      # Dockerfile, manifest.yaml, publish.sh, build-rootfs-image.sh,
│                                            # image/ (systemd units, sudoers, Caddyfile, postgresql.conf.d, pg_ident)
└── tutorials/django-int-to-bigint-without-downtime/
    ├── index.md
    └── __static__/cover.png
```

Suggested tutorial title: **"Why Does a 3 GiB Upload Show as −1 GiB? A Zero-Downtime Int to BigInt Migration in Django"**. The tutorial name (slug) is `django-int-to-bigint-without-downtime`.

## 4. Learner path and grading

Each section follows the same shape: predict, change one layer, deploy, observe, and explain. The graders check live state and the fleet's own measurements, never the learner's prose or a marker file. Failure windows come from `deploys.jsonl`, so the intentional outages in sections 2 and 3 do not count against later checks.

| § | Learner action and visible result | Task | Verification rule |
|---|---|---|---|
| 1 | Open Filedrop: "My uploads" already shows a negative size. Upload both test files from the VM panel; they show 1.50 GiB and −1.00 GiB. Find `| 0` in the client and the row in `psql`, and get a 500 by sending the unwrapped size with `curl`. Build the read/write inventory. | `verify_bug_reproduced`, `verify_wrap_predicted` (user input) | Rows for both test files exist from the learner's browser (non-synthetic, owner `laborant`), with `size` 1,610,612,736 and −1,073,741,824. The input equals `1073741824` (commas and spaces stripped). |
| 2 | Generate the naive `AlterField` migration and read its SQL with `sqlmigrate`. Run the SQL in a rolled-back transaction with `\timing`, and watch the Traffic tab stall. Delete the migration. | `verify_rewrite_rehearsed` | The PG JSON log has an `ALTER TABLE ... "size" TYPE bigint` statement of 1 s or more. The fleet recorded a stall (latency of 5 s or more, or failures) overlapping it. The column is still `integer`, and no naive migration is applied. |
| 3 | Add `size_bytes = BigIntegerField(null=True)` and read its `sqlmigrate`. Deploy once while a transaction is left open in the second terminal (the deploy fails after 5 s), end the transaction, and deploy again. | `verify_expand_column` | The column is `bigint`, nullable, and has no default. Its migration is applied through Django. The successful deploy has zero fleet failures in its window. |
| 4 | Accept an optional `size_bytes` in register and complete. Write it in `register_upload()` and in the `.update()` in `complete_upload()`, and add it to responses. Deploy and probe with `curl`. | `verify_backend_dual_write` | Grader probes: a request with `size` only stores NULL in `size_bytes`. A request with both fields stores both values, at register and at complete. A negative `size_bytes` gets a 400. Responses include `size_bytes`. No failures since the deploy. |
| 5 | In React, make `sizeFields()` also send `size_bytes: file.size`. Bump `CLIENT_VERSION` to 2, then build, deploy, and reload. Upload `large-3GiB.bin` again: the UI still shows −1.00 GiB, but the row's `size_bytes` is right. | `verify_frontend_dual_write` | `/version.json` reports version 2 from a new build. A non-synthetic upload from that build sent `size_bytes` in both register and complete, and stored `size_bytes = 3221225472`. No contract errors or failures since the frontend deploy. |
| 6 | Wait until client usage shows no `web@1`. Write the batched backfill loop and run it. Find the wrapped values it copied, then write the repair loop against storage and run it. Look at the table statistics and run `VACUUM (ANALYZE)`. | `verify_backfill`, `verify_sizes_repaired` | Backfill: no `size_bytes IS NULL`. Every row has `size` equal to `size_bytes` wrapped to 32 bits. Zero fleet failures and a p99 under 2 s over the run. Repair: every complete row since `LIMIT_RAISED_AT` matches its stored file's size. The seed fingerprint of true sizes matches `size_bytes`. |
| 7 | Add the index concurrently. Make `size_bytes` `NOT NULL` with `NOT VALID` + `VALIDATE`, and `size` nullable. Move the server's reads to `size_bytes`, deploy, and check `EXPLAIN`. Then make the client display `size_bytes` (`web@3`), deploy, and reload: every file shows its true size. | `verify_reads_switched`, `verify_true_sizes_shown` | Server: `size_bytes` is `NOT NULL` and has a valid index, and `size` is nullable. Under `EXPLAIN`, the largest-files query uses the new index. The API orders and sums by `size_bytes`, and no fleet request in the deploy window took 5 s or more. Client: `/version.json` reports version 3, and a non-synthetic request came from that build. The fleet has recorded no wrong sizes shown by `web@3` tabs since the deploy. The API returns `size_bytes = 3221225472` for the learner's `large-3GiB.bin` rows. |
| 8 | Confirm in numbers that the switch worked. Remove `size` from the client (`tsc` finds every use) and ship `web@4`. Remove `size` from the API and from Django's state (no SQL), then drop the column in a later migration. | `verify_contract_complete` | The `size` column is gone. `/version.json` reports version 4, and no non-synthetic request from that build sent `size`. The seed fingerprint matches. The last 3 minutes have no failures or contract errors. Every deploy since §4 has zero failures in its window. |

The tutorial body for each section follows. Code blocks show the starter TODO and the replacement, as 15million does. All outputs in `index.md` must come from the release test run; the outputs below only describe their shape.

### 4.1 Reproduce the bug

The learner opens the Filedrop and Traffic tabs. "My uploads" shows the seeded keynote at −768 MiB. The Traffic tab counts other users' large uploads shown with the wrong size.

Prompt: *Predict what Filedrop will show for each test file.* The learner uploads both from **Upload from this VM**: `small-1.5GiB.bin` shows 1.50 GiB, `large-3GiB.bin` shows −1.00 GiB, and the storage meter goes down. Then, in the terminal:

```bash
psql service=filedrop -c "SELECT id, name, size FROM uploads_upload
  WHERE owner = 'laborant' ORDER BY id DESC LIMIT 4;"
cd /home/laborant/filedrop && rg -n 'size' frontend/src/api.ts
git log --oneline && git show HEAD -- uploads/limits.py
```

The explanation covers:

- What `| 0` does: it keeps the low 32 bits as a signed number, so 3 GiB − 4 GiB = −1 GiB.
- That this line stands in for the original incident's Kotlin `Int`. Kotlin picks `Int` by default, so the overflow there needed no deliberate code. TypeScript's `number` is exact up to 2^53, so a web client wraps only when it is told to.
- That the commit raising the limit to 5 TiB is what exposed the bug.

To show that PostgreSQL itself never wraps, the learner sends the true size:

```bash
curl -sS -i -X POST http://127.0.0.1/api/uploads/ \
  -H 'content-type: application/json' -H 'x-filedrop-user: laborant' \
  -d '{"name":"unwrapped.bin","content_type":"application/octet-stream","size":3221225472}'
journalctl -u 'filedrop-api@*' --since -2min --no-pager | grep -m1 NumericValueOutOfRange
psql service=filedrop -c '\d uploads_upload'
```

It gets a 500, and the journal shows `integer out of range`. The point to draw out: fixing only the client turns wrong sizes into failed uploads, and fixing only the column (section 2) changes nothing the client sends.

Then the inventory command (`rg -n '\bsize\b' ...`) produces the read/write table. A user-input task asks: *What will `size` hold for a 5 GiB (5,368,709,120-byte) file?* The answer is 1,073,741,824. The `#completed` text points out that such a row looks normal, like the 4.6 GiB dump in "My uploads".

### 4.2 Rehearse the one-line fix

Prompt: *Predict how long the table is unavailable if we change the column type.*

The learner changes `size` to `models.BigIntegerField(db_index=True)` and runs:

```bash
cd /home/laborant/filedrop
uv run manage.py makemigrations uploads --name naive_bigint
uv run manage.py sqlmigrate uploads 0002
```

`sqlmigrate` shows Django's `ALTER TABLE "uploads_upload" ALTER COLUMN "size" TYPE bigint USING "size"::bigint;`. Phase A confirms the exact text, including any index statements. The learner runs it in a rolled-back transaction while watching the Traffic tab:

```bash
psql service=filedrop <<'SQL'
\timing on
BEGIN;
SET LOCAL statement_timeout = '120s';
ALTER TABLE "uploads_upload" ALTER COLUMN "size" TYPE bigint USING "size"::bigint;
ROLLBACK;
SQL
```

During the rewrite, the second terminal can run `psql service=filedrop -f /opt/bigint-lab/sql/blocking.sql`, which lists waiting queries from `pg_blocking_pids()`.

Afterwards, `git checkout uploads/models.py && rm uploads/migrations/0002_naive_bigint.py`.

The explanation covers:

- The rewrite copies every row and rebuilds every index while holding the strongest lock.
- The time grows with the table: 5 million rows here, and hours for billions.
- `log_lock_waits` lines in `/var/log/postgresql/postgresql-18-main.log` show who waited.
- The rewrite writes about one table's worth of WAL, which replicas must replay.
- Gunicorn's sync workers all block on the lock, so Caddy and the fleet see timeouts.
- Even after the rewrite, every client still sends wrapped values and the API still says 32 bits, so nothing on screen would change.

A remark notes that `PositiveIntegerField` has the same 2 GiB − 1 limit, and that `PositiveBigIntegerField` adds a `CHECK` constraint. Phase A must measure whether `ADD COLUMN` with that `CHECK` scans the table under the lock. If it does, keep `BigIntegerField` and show the `CHECK ... NOT VALID` method as a "Going further" note.

### 4.3 Expand: add a nullable column

```python
    size = models.IntegerField(db_index=True)  # bytes, as the client declared them
    # TODO (step 3): Add size_bytes as a nullable BigIntegerField, without an index.
```

The replacement is `size_bytes = models.BigIntegerField(null=True)`. The learner runs `makemigrations uploads`, `sqlmigrate uploads 0002` (`ALTER TABLE ... ADD COLUMN "size_bytes" bigint NULL;`), and `uv run pytest -q`.

The explanation covers:

- Nullable with no default changes only the catalog. Existing rows read as NULL, meaning "not known yet".
- The old code never names the column, so it keeps working during the rollout window.
- A `default=0` would be fast on PostgreSQL 11+ but would store wrong data.
- `db_index=True` would build the index with a blocking `CREATE INDEX` now, and would slow the backfill. The index comes in step 7.

**The lock queue.** In the second terminal:

```sql
psql service=filedrop
BEGIN;
SELECT id, size FROM uploads_upload WHERE id = 1;
-- leave this open
```

In the first terminal, `sudo /opt/bigint-lab/toolbox/deploy.sh backend` waits, then fails after 5 s with `canceling statement due to lock timeout`, and reports that nothing was rolled out. The Traffic tab shows a 5-second latency bump and no failures. The PostgreSQL log shows `still waiting for AccessExclusiveLock`.

The learner types `ROLLBACK;` in the second terminal and deploys again, which succeeds. A remark gives the test VM's numbers with no `lock_timeout`: every request waits for as long as the transaction stays open. It also names `idle_in_transaction_session_timeout` as the production guard.

### 4.4 Backend dual writes

Starter `uploads/services.py`:

```python
def register_upload(*, owner: str, name: str, content_type: str, size: int) -> Upload:
    # TODO (step 4): Accept size_bytes and write it to the new column.
    return Upload.objects.create(owner=owner, name=name, content_type=content_type, size=size)


def complete_upload(upload_id: int, *, size: int) -> int:
    # TODO (step 4): This .update() is the second writer. Write size_bytes here too.
    return Upload.objects.filter(pk=upload_id, status=Upload.Status.PENDING).update(
        size=size, status=Upload.Status.COMPLETE, completed_at=timezone.now()
    )
```

In the replacement, both functions take `size_bytes: int | None = None` and pass it to `create()` and to `.update()`.

Starter `uploads/serializers.py`, shared by register and complete:

```python
class SizeFields(serializers.Serializer):
    size = serializers.IntegerField()  # a 32-bit integer in the API docs; never range-checked
    # TODO (step 4): Accept an optional size_bytes: a whole number of bytes, 0 or more.
```

The replacement adds `size_bytes = serializers.IntegerField(min_value=0, required=False)`. The response serializer gains `size_bytes = serializers.IntegerField(read_only=True)`, which is null for rows that have not been backfilled yet. Reads stay on `size`.

The learner deploys, sends `curl` probes, and checks drift:

```bash
H=(-H 'content-type: application/json' -H 'x-filedrop-user: laborant')
curl -s http://127.0.0.1/api/uploads/ "${H[@]}" \
  -d '{"name":"probe-old.bin","content_type":"application/octet-stream","size":1024}' | jq '{id, size, size_bytes}'
curl -s http://127.0.0.1/api/uploads/ "${H[@]}" \
  -d '{"name":"probe-new.bin","content_type":"application/octet-stream","size":-1073741824,"size_bytes":3221225472}' | jq '{id, size, size_bytes}'
psql service=filedrop -f /opt/bigint-lab/sql/drift.sql
```

The explanation covers:

- The old column is still the source of truth for every read.
- **Why NULL and not a copy of `size`** (the user's design). For a `web@1` request, the server has only the wrapped number. Copying it would put a wrong value into the new column, with nothing to mark it as wrong. NULL means "not known yet", and step 6 fills it.
- `.update()` skips `save()`, so a dual write placed in `save()` would miss every completion.
- Why `min_value=0` goes on `size_bytes` but not on `size`. On `size`, it would turn every large upload from a `web@1` tab into a 400. That is a product decision (fail loudly, or store wrong data), and a 5 GiB file would still pass with +1 GiB.
- A remark covers the database trigger alternative. It catches every writer, including raw SQL, but the logic is hidden, it has to be removed with its own migration, and here it would only have the wrapped number to copy.

### 4.5 Frontend dual writes

This section first explains the API's parallel change. A Kotlin client decodes `size` into an `Int`, so the API adds `size_bytes` rather than widening `size`, and every client has to move to it.

Starter `frontend/src/api.ts`:

```ts
export function sizeFields(file: FileLike): SizeFields {
  // TODO (step 5): Also send the exact size as size_bytes.
  return { size: file.size | 0 }; // the API's size is a 32-bit integer
}
```

The replacement:

```ts
  return { size: file.size | 0, size_bytes: file.size };
```

Also, `SizeFields` gets `size_bytes: number`, `Upload` gets `size_bytes: number | null` (not displayed yet), and `CLIENT_VERSION` becomes 2. Then:

```bash
npm --prefix /home/laborant/filedrop/frontend run build
sudo /opt/bigint-lab/toolbox/deploy.sh frontend
curl -s http://127.0.0.1/version.json | jq
```

Prompt: *Reload the Filedrop tab and upload `large-3GiB.bin` again. What will it show?* It still shows −1.00 GiB, because the UI reads `size`. The database has the right number:

```bash
psql service=filedrop -c "SELECT id, name, size, size_bytes FROM uploads_upload
  WHERE owner = 'laborant' ORDER BY id DESC LIMIT 3;"
curl -s 'http://127.0.0.1/api/internal/client-usage?minutes=5' | jq
```

Client usage shows the share of `web@1` falling as the fleet's tabs reload.

The explanation covers:

- **No flag.** The server has accepted `size_bytes` since step 4, so a client can start sending it at any time, and the deploy is the release. The rollback is `sudo deploy.sh frontend --previous`.
- **Why keep sending `size`.** The server requires it, the column is `NOT NULL`, and reads use it. A backend rolled back to the starter would ignore `size_bytes`, because DRF ignores unknown fields (the tolerant reader).
- **Why not just drop `| 0`.** Sending the real number in `size` gets section 1's 500, so every large upload would fail.
- The learner's own tab was a stale `web@1` client until it reloaded.

### 4.6 Backfill and repair

**6a, wait for old tabs.** Prompt: *What happens to a row written by a `web@1` tab after the backfill has passed its ID?* It keeps NULL. The learner waits until client usage shows no `size`-only requests for 2 minutes. The backfill can safely be run again, but waiting is cheaper.

**6b, the backfill.** Prompt: *What happens if we run one `UPDATE` for all 5 million rows?* A remark gives the release run's numbers instead of making the learner cause another outage. One statement locks every row it touches until it commits, so downloads of recent files queue behind it. It also writes a burst of WAL and doubles the dead tuples in one go.

Starter loop in `uploads/management/commands/backfill_size_bytes.py`:

```python
        last_id = Upload.objects.aggregate(Max("id"))["id__max"] or 0
        lo = start_id
        while lo <= last_id:
            hi = lo + batch_size
            # TODO (step 6): In one UPDATE statement, copy size into size_bytes
            # for rows with lo <= id < hi that still have size_bytes IS NULL.
            updated = 0
            progress.batch(lo, hi, updated)
            lo = hi
            time.sleep(sleep)
```

The replacement is `Upload.objects.filter(id__gte=lo, id__lt=hi, size_bytes__isnull=True).update(size_bytes=F("size"))`. A hint box shows the anti-pattern (`for u in Upload.objects.filter(...): u.size_bytes = u.size; u.save()`) and its three problems:

- It loads millions of objects into memory.
- `save()` rewrites every column, so it can undo a concurrent `download_count` update (a lost update).
- It is about 100 times slower.

```bash
uv run manage.py backfill_size_bytes --batch-size 5000 --sleep 0.05
psql service=filedrop -f /opt/bigint-lab/sql/drift.sql
```

`drift.sql` reports three counts:

- `missing`: rows where `size_bytes` is NULL
- `negative`: rows where `size_bytes` is below zero
- `disagree`: rows where `size` differs from `size_bytes` wrapped to 32 bits, that is `((size_bytes + 2^31) % 2^32) - 2^31`

**6c, the backfill copied the bug.** `missing` is 0, but `negative` is about 50: the seeded rows plus the learner's own uploads from section 1.

Prompt: *Are the negative rows the only wrong ones?* No. Files from 4 to 6 GiB wrapped to positive numbers, like the 4.6 GiB dump (the answer to section 1's question), and only the stored files know their true size. Rows from before `LIMIT_RAISED_AT` cannot be wrong, because the client refused files over 2 GiB − 1 until then. So the repair checks every complete row since that time: about 20,000 seeded rows plus the session's own uploads. Phase A sets the real number.

Starter loop in `uploads/management/commands/repair_sizes.py`:

```python
        rows = (
            Upload.objects.filter(status=Upload.Status.COMPLETE, created_at__gte=since)
            .order_by("id")
            .values_list("id", "file_key", "size_bytes")
        )
        for batch in itertools.batched(rows.iterator(chunk_size=1000), 1000):
            fixed = 0
            for pk, key, size_bytes in batch:
                stored = default_storage.size(f"uploads/{key}")  # os.stat here; a HEAD request on S3
                # TODO (step 6): If size_bytes differs from the stored size, set it to the stored size.
                # Only update the row if size_bytes still holds the value you read.
            progress.batch(batch[0][0], batch[-1][0], fixed)
            time.sleep(sleep)
```

The replacement:

```python
                if stored != size_bytes:
                    fixed += Upload.objects.filter(pk=pk, size_bytes=size_bytes).update(size_bytes=stored)
```

The learner runs `repair_sizes --dry-run`, then the real run, then `drift.sql` again. `negative` is 0 now. `disagree` stays 0, which shows that the repair changed only the bits that `size` could not hold. Then:

```bash
psql service=filedrop -f /opt/bigint-lab/sql/table-stats.sql   # n_tup_upd, n_tup_hot_upd, n_dead_tup, size
psql service=filedrop -c 'VACUUM (ANALYZE) uploads_upload;'
```

The explanation covers:

- primary-key ranges rather than `OFFSET`
- the single statement, which has no read-modify-write race with the dual writes
- the job can be run again safely (it skips rows that are not NULL) and resumed from where it stopped (`--start-id`)
- the throttle, and why rows inserted during the run already have their value
- the HOT and dead-tuple numbers
- in production, throttling on replica lag
- A backfill copies what is there, so check the old data before trusting it.
- Repair from the source of truth, limited to the rows that could be wrong.
- `filter(pk=pk, size_bytes=size_bytes)` is a compare-and-set, so it never overwrites a value written after the read.
- Production equivalents: one `HEAD` per object, or, for millions of objects, an S3 Inventory report loaded into a table and joined in SQL.
- One pass could backfill and repair together. The tutorial splits them so the learner sees the backfill copy the bug.
- `size` keeps the wrong value in those rows, because it cannot hold the right one, and it is going away.

### 4.7 Switch reads to `size_bytes`

Prompt: *What does the "Largest files" query do on 5 million rows if it orders by a column with no index?* The learner runs `EXPLAIN` on `ORDER BY size_bytes DESC LIMIT 20` and sees a sequential scan with a top-N sort.

**7a, index.** Add `models.Index(fields=["size_bytes"], name="upload_size_bytes_idx")` to `Meta.indexes`. `makemigrations` generates `AddIndex`, and `sqlmigrate` shows a plain `CREATE INDEX`, which blocks writes. The learner edits the migration:

```python
from django.contrib.postgres.operations import AddIndexConcurrently

class Migration(migrations.Migration):
    atomic = False
    dependencies = [("uploads", "0002_upload_size_bytes")]
    operations = [
        AddIndexConcurrently("upload", models.Index(fields=["size_bytes"], name="upload_size_bytes_idx")),
    ]
```

**7b, constraints.** The model becomes `size = models.IntegerField(null=True, db_index=True)` and `size_bytes = models.BigIntegerField()`. `makemigrations` asks for a default for existing NULLs. The learner chooses "ignore for now", because the backfill already guaranteed there are none. `sqlmigrate` shows `SET NOT NULL`, and the learner replaces that operation:

```python
class Migration(migrations.Migration):
    atomic = False  # each statement commits on its own; VALIDATE must not run inside the ADD's lock
    dependencies = [("uploads", "0003_upload_size_bytes_idx")]
    operations = [
        migrations.AlterField("upload", "size", models.IntegerField(null=True, db_index=True)),
        migrations.SeparateDatabaseAndState(
            database_operations=[
                migrations.RunSQL(
                    "ALTER TABLE uploads_upload ADD CONSTRAINT upload_size_bytes_not_null "
                    "NOT NULL size_bytes NOT VALID",
                    reverse_sql="ALTER TABLE uploads_upload ALTER COLUMN size_bytes DROP NOT NULL",
                ),
                migrations.RunSQL(
                    "ALTER TABLE uploads_upload VALIDATE CONSTRAINT upload_size_bytes_not_null",
                    reverse_sql=migrations.RunSQL.noop,
                ),
            ],
            state_operations=[migrations.AlterField("upload", "size_bytes", models.BigIntegerField())],
        ),
    ]
```

Phase A must confirm three things on 18.7:

- the exact `ADD CONSTRAINT ... NOT NULL ... NOT VALID` syntax
- that a validated constraint marks the column `NOT NULL` in `\d`
- that the reverse SQL works

**7c, server reads.** The changes:

- The list view uses `order_by("-size_bytes")`. The API parameter `ordering=-size` keeps its name.
- Stats use `Sum`/`Max("size_bytes")`, and the admin uses `size_bytes`.
- In the request serializers, `size_bytes` becomes required, because the column is now `NOT NULL` and every remaining client sends it. `size` becomes optional, and the writers store it only when it is sent.
- Responses keep `size` from the old column, because `web@2` tabs still display it.

**7d, deploy and check.** The deploy output shows both migrations with their timings. Then `\d uploads_upload`, `EXPLAIN` (`Index Scan Backward using upload_size_bytes_idx`), and a flat p99 on the Traffic tab. A hint covers an `INVALID` index after a failed concurrent build: `DROP INDEX CONCURRENTLY`, then deploy again.

**7e, client reads (`web@3`).** `MyUploads`, `LargestFiles`, and `StorageMeter` show `size_bytes`. `Upload.size_bytes` becomes `number`, because it can no longer be null, and `CLIENT_VERSION` becomes 3.

Prompt: *Which rows in "My uploads" will change?* The learner builds, deploys, and reloads:

- `large-3GiB.bin` shows 3.00 GiB, and so does the copy uploaded in section 1, because the repair fixed it.
- The keynote shows 3.25 GiB, and the dump shows 4.60 GiB.
- The storage meter jumps.
- "Largest files" now starts with the seeded files over 5 GiB.
- On the Traffic tab, wrong sizes shown fall to zero as tabs reload into `web@3`.

A remark: there is no point of no return yet. Every row still has `size`, so reads could move back to it. That changes in step 8.

### 4.8 Contract: remove `size` everywhere

**8a, confirm the switch worked.** This is the user's "confirmed everything is working fine", in numbers:

| Check | How | Expected |
|---|---|---|
| No client reads `size` any more | `client-usage?minutes=15` | only `web@3` |
| The data agrees with itself | `drift.sql` | `missing`, `negative`, and `disagree` all 0 |
| The data agrees with storage | `repair_sizes --dry-run` | `fixed 0` |
| Users see true sizes | Traffic tab since 7e | zero failures, contract errors, and wrong sizes shown |

A remark: with mobile apps, the first check can take months, so teams set a minimum supported version or keep the old field for good.

**8b, client (`web@4`).** Delete `size` from `SizeFields` and `Upload` in `types.ts`, and run the build. `tsc` prints every remaining use, including the `| 0` line in `sizeFields()`, and the tutorial shows that output: the compiler is the inventory. Fix each use, set `CLIENT_VERSION = 4`, then build and deploy.

A remark marks **the point of no return**. From the first `web@4` upload on, rows have no `size`, so moving reads back to `size` would lose those rows' sizes. Until now, every rollback was a redeploy.

**8c, API and Django state.** Remove `size` from the serializers, services, admin, and model.

- In requests: `web@3` tabs still send `size`, and DRF ignores it.
- In responses: no tab reads `size` any more.

`makemigrations` generates `RemoveField`, and `sqlmigrate` shows `DROP COLUMN`.

Prompt: *What does the old code do during the rollout window if the column is gone?* It fails with `column uploads_upload.size does not exist`, because Django names every column in its `SELECT`s and `INSERT`s. A remark shows the release run's failures for the one-step version. The learner wraps the operation:

```python
operations = [
    migrations.SeparateDatabaseAndState(
        state_operations=[migrations.RemoveField("upload", "size")],
        database_operations=[],
    ),
]
```

`sqlmigrate` now shows no SQL. Deploy. The column is nullable, so `INSERT`s without it succeed.

**8d, drop the column.** `uv run manage.py makemigrations uploads --empty --name drop_size_column`, with:

```python
operations = [
    migrations.RunSQL(
        "ALTER TABLE uploads_upload DROP COLUMN size",
        reverse_sql="ALTER TABLE uploads_upload ADD COLUMN size integer NULL",  # structure only; data is gone
    ),
]
```

Deploy. Nothing that runs now names `size`, so the drop is safe. The old `size` index goes with the column.

**8e, what skipping 8a costs.** This is a negative demo, shown as a remark with the release run's numbers. If `size` leaves the responses while `web@2` tabs are still open, those tabs show "NaN" sizes, and the Traffic tab counts contract errors until the last one reloads. The grader requires 3 clean minutes, and its hint says why.

**8f, final state.** Run `\d uploads_upload`, `/opt/bigint-lab/toolbox/integrity.sh` (the seed fingerprint recomputed over `size_bytes`), and `git log --oneline`.

### 4.9 Learner aids beyond the six steps

The user asked for any further details that would help a learner. The plan adds:

- **Reproduction in the UI and the inventory** (§4.1). Two failure modes: silently wrong data when the client wraps, and a loud failure when the database refuses. Every later step refers to the table of readers and writers.
- **The naive rewrite as a measured experiment** (§4.2), not a warning.
- **The lock queue and `lock_timeout`** (§4.3), the most common outage from a "fast" migration.
- **Find every writer** (§4.4). `.update()` bypasses `save()`, triggers are the alternative, and NULL is safer than copying a value you can't trust.
- **The API's own parallel change without flags** (§4.5): deploy order, the tolerant reader, client-version telemetry, and rollback by redeploy.
- **Backfill mechanics** (§4.6): key ranges, a single `F()` statement, runs that are safe to repeat and resume, HOT updates and bloat, and `VACUUM`.
- **A backfill copies the bug** (§4.6). Repair from the source of truth, limited to the rows that could be wrong, with compare-and-set updates.
- **The index** (§4.7): concurrent builds, recovery from an invalid index, and indexing after the backfill.
- **NOT NULL without a scan under lock** (§4.7), using PG 18's `NOT VALID`, with a remark on the older `CHECK` method.
- **Expand server first, contract client first** (§3.5, §4.7, §4.8).
- **The point of no return** (§4.8): the first row written without `size`.
- **The compiler as an inventory** (§4.8), with `SeparateDatabaseAndState` for a column Django should forget before PostgreSQL drops it.
- **The compatibility matrix**, a table in the tutorial just before "What the numbers show". It lists which schema, server code, and client versions run together at every deploy, and why each combination is safe:

| Moment | Schema | Server code serving | Clients | Why it is safe |
|---|---|---|---|---|
| §3 migrate and rollout | `+ size_bytes NULL` | starter and expand release | `web@1` | the starter never names `size_bytes` |
| §4 rollout | same | expand and dual-write releases | `web@1` | `web@1` sends only `size`; both releases store it, and `size_bytes` stays NULL |
| §5 deploy | same | dual-write | `web@1`, `web@2` | the server accepts both request shapes |
| §6 backfill and repair | same | dual-write | `web@2` | `web@1` has gone, so no new NULLs appear; both updates skip rows that already hold the right value |
| §7 migrate and rollout | `size` nullable; `size_bytes NOT NULL` + index | dual-write and read-switched | `web@2` | every client sends `size_bytes`; both releases still return `size` |
| §7 client deploy | same | read-switched | `web@2`, `web@3` | responses carry both fields |
| §8b client deploy | same | read-switched | `web@3`, `web@4` | `size` is optional in requests and nullable in the table |
| §8c rollout | same | read-switched and state-only removal | `web@3`, `web@4` | no tab reads `size`; DRF ignores the `size` that `web@3` sends |
| §8d drop | no `size` | state-only removal | `web@3`, `web@4` | no running code names `size` |

- **A rollback table**: what undoes each step (a reverse migration, `deploy.sh frontend --previous`, or redeploying the previous backend release), and which steps have no undo (§8b's first row without `size`, and §8d).
- **"Going further"**:
  - `AutoField` primary keys and the foreign keys that point to them
  - renaming `size_bytes` back to `size` in Python only, with `db_column="size_bytes"`
  - reconciling against S3 Inventory instead of `HEAD` requests
  - replicas and logical-replication consumers
  - `pg_repack`
  - backups taken in the middle of a migration
  - other services that query the table directly

### 4.10 "What the numbers show"

Close with one table built by `harness/measure.sh` from the release run (the PG JSON log, fleet metrics, and `deploys.jsonl`):

| Change | Lock taken | Held / ran for | Fleet failures |
|---|---|---:|---:|
| `ALTER COLUMN ... TYPE bigint` (rolled back) | `ACCESS EXCLUSIVE`, full rewrite | measured | measured |
| `ADD COLUMN size_bytes bigint NULL` | `ACCESS EXCLUSIVE`, catalog only | measured (ms) | 0 |
| Same, behind an open transaction, with `lock_timeout=5s` | waited, then gave up | 5 s | 0 |
| Batched backfill | row locks per batch | measured | 0 |
| Repair against storage | one row lock per fix | measured | 0 |
| `CREATE INDEX CONCURRENTLY` | `SHARE UPDATE EXCLUSIVE` | measured | 0 |
| `NOT NULL ... NOT VALID` + `VALIDATE` | brief `ACCESS EXCLUSIVE`, then `SHARE UPDATE EXCLUSIVE` scan | measured | 0 |
| `DROP NOT NULL`, `DROP COLUMN` | `ACCESS EXCLUSIVE`, catalog only | measured (ms) | 0 |

## 5. Implementation details

### 5.1 App and reference solutions

`app/` is the starter. `solutions/step-NN/` holds the reference end state of each step:

- a patch against the previous step
- the migration files
- `post.sh`, which deploys, uploads the test files from a script where the step needs them, waits for stale tabs to drain, and runs the backfill and repair

`harness/apply_step.sh` and `toolbox/checkpoint.sh` share one implementation. Every patch must apply to the previous step's reference state and pass `pytest`, `makemigrations --check`, and `tsc -b`. The tests grow with the steps: dual-write probes, the serializer contract, the backfill on mixed NULL and non-NULL ranges, and the repair on wrapped negative and positive values.

### 5.2 API contract per step

| After § | Register and complete accept | Responses carry |
|---|---|---|
| start | `size` (required, any integer; `web@1` sends it wrapped) | `size` |
| 4 | `size` (required) and an optional `size_bytes` (0 or more) | `size`, and `size_bytes` (null until backfilled) |
| 7 | `size_bytes` (required) and an optional `size` | `size`, `size_bytes` |
| 8 | `size_bytes` (required); `size` is ignored | `size_bytes` |

`max_upload_bytes` stays at 5 TiB throughout. Validation errors use status 400 with DRF's field errors.

### 5.3 Frontend

The React client needs only the upload panel, the two lists, and the storage meter. Its job is to make the bug and the contract visible, not to be a product.

- `formatBytes` handles negative numbers, and every size has an exact-bytes tooltip. The bug has to be readable on screen, not just "NaN".
- The storage meter reads "X of 50 GiB", so a negative upload visibly gives storage back.
- The VM panel lists files from `GET /api/lab/vm-files`. An upload from it calls `registerUpload(sizeFields(file))`, `importVmFile(id, name)`, and `completeUpload(id, sizeFields(file))`. The file picker uses the same calls, with `uploadContent` in place of the import.
- The `X-Filedrop-Client` and `X-Filedrop-User` headers and the `version.json` plugin come prewritten.

### 5.4 Fleet

The fleet is a Go module, using only the standard library where practical.

**Configuration** (`/etc/bigint-lab/fleet.env`): tab count, rate, action mix, the reload means and cap, and the client timeout.

**Behaviour:**

- Polls `/version.json` and `/api/config`.
- Uses the deployed build hash in its `X-Filedrop-Client` header, with `X-Filedrop-Synthetic: fleet`.
- Imports large files from `/srv/filedrop/test-files/fleet/` (sparse files from 2.2 to 6 GiB, which the VM panel does not list) and sends small uploads as zero-filled bodies.
- Picks rows for downloads from the last 7 days, using an ID range it reads at start.
- Writes one metrics line per second with `O_APPEND`, and rotates after 2 hours.

**Endpoints:** `GET /status` gives the current per-second window and totals. `GET /api/series?minutes=N` feeds the dashboard.

**Behaviour across deploys:** the fleet never retries a request itself. Caddy's `lb_try_duration` can retry a request on the other color, and the fleet never sees that retry. So the fleet reports every real failure, including the intended ones in §2 and §3.

### 5.5 Toolbox

- **`deploy.sh backend|frontend [--previous]`**: as in §3.5. It prints a short log and writes one JSON line per deploy. A failed backend deploy leaves the serving color untouched.
- **Caddy**: `reverse_proxy 127.0.0.1:8001 127.0.0.1:8002` with an active `/healthz` check every 1 s, `lb_try_duration 5s`, and gunicorn graceful shutdown. Phase A must prove **zero failed fleet requests across 20 consecutive deploys** under load. If blue/green with Caddy cannot meet that, compare a gunicorn `HUP` reload with `--chdir` on the `current` symlink, and record the choice.
- **`make-files.py`**, run by a oneshot unit at boot. It creates the test files, the fleet's large files, and a sparse file in `/srv/filedrop/media/uploads/` for every seeded upload from the last 7 days, using `truncate` and a size manifest in the image. It skips files that already exist, so it is safe to run again. Nothing sparse is stored in the image: image layers would keep the zeros.
- **`checkpoint.sh N`**:
  1. Archive the learner's repository to `~/filedrop.before-checkpoint-<ts>`.
  2. Reset to the reference state at the start of section N.
  3. Apply each earlier step's `post.sh` (deploys, backfill, repair).
  4. Print what it did.

  Target: under 6 minutes for N=8, which is dominated by the backfill.
- **`reset.sh`**:
  1. Stop the services.
  2. Restore the seeded database from the image's `pg_dump -Fc` with `pg_restore -j 2`, or from a copy of the data directory, whichever Phase A finds faster.
  3. Delete the session's uploaded files and rerun `make-files.py`.
  4. Reset the repository to the starter commits, keeping a backup.
  5. Redeploy the starter, restart the fleet, and archive the state.
- **`integrity.sh`**: recomputes the seed fingerprint and prints whether it matches.
- **SQL helpers**: `blocking.sql` (`pg_blocking_pids`, lock modes, waiting queries), `drift.sql` (§4.6), and `table-stats.sql`.

### 5.6 Database

**Cluster:** a PGDG PostgreSQL 18.7 cluster, `18/main`. The `conf.d` settings:

- `shared_buffers = 1GB`, `max_wal_size = 2GB`
- `log_lock_waits = on`, `deadlock_timeout = 1s`
- `log_min_duration_statement = 1000`, `log_statement = ddl`
- `logging_collector = on` with `log_destination = 'stderr,jsonlog'`: plain text for the learner, JSON for graders
- `shared_preload_libraries = pg_stat_statements`
- `idle_in_transaction_session_timeout = 0`, left off on purpose for step 3 and explained in the tutorial

**Seed:** 5,000,000 rows (adjusted in Phase A), generated with `setseed` and `generate_series`. Rows have about 5,000 synthetic owners, plus about 30 rows for `laborant`.

- **Before `LIMIT_RAISED_AT`:**
  - log-normal sizes (median about 200 KB), capped at 2,147,483,647
  - about 1% between 1 GiB and that cap
  - ten rows at exactly 2,147,483,647, as boundary cases
- **After it** (the last 3 days, about 20,000 rows):
  - the same distribution, plus about 60 large uploads from 2 to 6 GiB, stored as the client wrapped them
  - about 45 of those come out negative and about 15 wrap to positive values
  - two are exactly 2 GiB, stored as −2,147,483,648
  - two of the large rows belong to `laborant`: the 3.25 GiB keynote (−768 MiB) and the 4.6 GiB dump (614 MiB)
- `created_at` is spread over two years.
- The file manifest lists the true size of every upload from the last 7 days. Filedrop keeps files for 7 days, and the rows stay for billing history.

**Bake the seeded cluster into the image** at build time (migrate the starter, seed, `VACUUM ANALYZE`, `CHECKPOINT`, stop), unless Phase A shows that seeding at first boot takes under 60 s and the image size matters more.

**Fingerprint:** stored in `/var/lib/bigint-lab/seed-fingerprint.json`. It holds the count, the sum, and per-100k-ID-chunk MD5s of `id:true_size` over the seeded rows. Before step 6 it matches nothing in the table. After the repair it matches `size_bytes`. It is world-readable; it is not a secret.

### 5.7 Graders

The graders follow 15million's `tasks/grading.py` pattern:

- Each is Python standard library, run by `/usr/bin/python3` as root.
- Each prints one line on success. On failure, it raises `CheckFailed` and writes the line to `/var/lib/bigint-lab/hints/<task>.txt`, which `hintcheck:` prints and deletes.

Shared helpers:

- `pg.py` runs `psql -XAt` as `grader`.
- `fleetwin.py` sums fleet metrics over a time window.
- `deploys.py` finds the latest successful deploy of a kind.
- `stored.py` reads the true sizes of stored files for a list of rows.

The rules:

- **Windows:** a failure counts only after the deploy that a step's check refers to has finished. The demonstrations in §2 and §3 fall before those windows.
- **Synthetic traffic:** checks about the learner's client use non-synthetic telemetry only. Grader probes send `X-Filedrop-Synthetic: grader` and use names starting with `grader-probe-`. They declare sizes but never send large bodies.
- **Cost:** checks are cheap and safe to repeat. Expensive work (`EXPLAIN`, fingerprints, storage comparisons) is cached by deploy ID.
- **Tasks never regress** (examiner semantics). So the checks look at end state plus recent health, not the full history, except where a step's own deploy window is the evidence.
- **Hints** say what was observed and where to look. Examples:
  - "A completion sent `size_bytes`, but the row has NULL: the `.update()` in `complete_upload()` still writes only `size`."
  - "`/version.json` still reports version 1: bump `CLIENT_VERSION` and rebuild."
  - "Rows with `size_bytes` NULL were written after your backfill by `web@1` tabs: run the backfill again (it skips filled rows)."
  - "37 rows since the limit was raised differ from their stored files, and 9 of them have a positive `size_bytes`: the repair has to compare every row, not only the negative ones."
  - "`upload_size_bytes_idx` exists but is INVALID."

**Negative demos** (`harness/negative_demos.sh`) do not have to fail graders. They must produce visible evidence in the Traffic tab and the logs. The demos are:

- the single-statement backfill
- a non-concurrent `AddIndex`
- a one-step `RemoveField`
- a dual write placed in `save()`
- removing `size` from responses while `web@2` tabs remain

The harness records the numbers for the tutorial's remarks.

## 6. Build, release, and verification plan

### Phase A: platform and stack spike

- Start a disposable `flexbox` playground with one VM at 4 vCPU / 8 GiB. Record CPU, RAM, and disk speed. Use `labctl` for every remote action. Free-tier limits are deferred, so this phase does not measure them.
- Check these on `ubuntu-26-04`:
  - PGDG PostgreSQL 18.7
  - uv-managed Python 3.14, and gunicorn 27 on it
  - Node 26 with TypeScript 7 + Vite 8
  - Caddy 2.11.9
- Seed 1, 2, 5, and 10 million rows. For each, measure the naive rewrite time, the backfill time at batch sizes 1k, 5k, and 20k with 50 ms sleep, `CREATE INDEX CONCURRENTLY`, `VALIDATE CONSTRAINT`, and `VACUUM`. Also measure the repair over the post-limit rows. Pick the count against the §2 goals.
- Prove these PostgreSQL, Django, and client details with real output:
  - the `sqlmigrate` text for each generated migration
  - `PGOPTIONS` reaching psycopg 3
  - PG 18 `NOT NULL ... NOT VALID` / `VALIDATE` and its reverse
  - whether `PositiveBigIntegerField`'s `ADD COLUMN ... CHECK` scans the table
  - the `makemigrations` prompt text for null-to-not-null
  - that DRF's `IntegerField` passes −1,073,741,824 and 3,221,225,472 through, and that the second one reaches PostgreSQL and fails with 22003
  - that the production Vite build keeps `file.size | 0` as written
- Prove zero-downtime deploys: 20 backend deploys, 20 frontend deploys, and 5 `--previous` rollbacks under fleet load, all with zero failures.
- Prove the storage paths on the playground's root drive:
  - files made by `make-files.py` stay sparse
  - importing a test file costs no disk space and takes under a second
  - small `PUT`s at the fleet's rate keep up
  - `default_storage.size()` over about 20,000 files fits the repair budget

### Phase B: app, fleet, and learner assets

- Build the starter app and its tests, the reference solutions for every step, the fleet and dashboard, the toolbox, the SQL helpers, and the graders.
- Run `apply_step.sh` 0→8 locally against a disposable PostgreSQL 18 container. This is app code, not playground content.
- Write `index.md` in the §4 order. Fill every output block from a real playground run, never from local runs. Keep each `#completed` slot to one sentence, as the authoring rules require.
- Build the rootfs Dockerfile. It is multi-stage: the Go build, the TypeScript builds, the uv cache, the npm cache, the seeded cluster, and the file manifest. Then:
  - Copy uv from `ghcr.io/astral-sh/uv`, pinned by digest.
  - Remove `laborant`'s general sudo, install the narrow sudoers file, and run `visudo -cf`.
  - Run `chmod -R go-w` on the sources before building (the umask lesson from the memory notes).

### Phase C: integration in a real playground

- Push a versioned image tag. New GHCR packages start private, so make the package public before the first playground start. Never re-push a tag, because the platform caches images by tag. Create the playground from `manifest.yaml`. `labctl playground create` adds a suffix, so keep the full name in the manifest.
- Run `harness/tutorial_walkthrough.sh PLAY_ID`. It follows every learner command and checks that each task fails before its action and passes after it. It drives the browser steps (the two VM uploads and the reloads) through the same API calls the React client makes.
- Run `harness/negative_demos.sh` and `harness/measure.sh`. Paste the measured outputs and the §4.10 table into `index.md`.
- Check `checkpoint.sh` for every N from a fresh session, and `reset.sh` after a full run.

### Phase D: publication

- `publish.sh` builds and pushes the next tag, updates `manifest.yaml`, and updates the registered playground. Then run `labctl content push` for the tutorial, as in 15million.
- Keep the tutorial a private draft until a fresh session passes the walkthrough. Publishing, changing visibility, and pushing images are outward-facing actions: ask the user before each one.
- Run the `labs-review-challenge` checklist on the tutorial where it applies (security, learning value, authoring rules). Record the results in `LEDGER.md`.

### Manifest sketch

```yaml
kind: playground
name: django-bigint-lab   # the registered name gets a suffix; keep the full name here
base: flexbox
title: Store Files Over 2 GB With a Zero-Downtime BigInt Migration
playground:
  networks:
    - name: local
      subnet: 172.16.0.0/24
  machines:
    - name: app-01
      users:
        - name: root
        - name: laborant
          default: true
          welcome: |
            Filedrop's code is in ~/filedrop. The API, database, and simulated
            users are already running. Test files are in ~/test-files, and
            lab tools are in ~/bigint-lab.
      drives:
        - source: oci://ghcr.io/lpmi-13/bigint-lab-rootfs:v1
          mount: /
          size: 20GiB
      network:
        interfaces:
          - network: local
            address: 172.16.0.2/24
      resources:
        cpuCount: 4
        ramSize: 8GiB
  tabs:
    - { id: terminal-1, kind: terminal, name: Terminal, machine: app-01 }
    - { id: terminal-2, kind: terminal, name: Second terminal, machine: app-01 }
    - { id: filedrop, kind: http-port, name: Filedrop, machine: app-01, number: 80, access: private }
    - { id: traffic, kind: http-port, name: Traffic, machine: app-01, number: 8081, access: private }
  initTasks:
    init_app_01_ready:
      name: init_app_01_ready
      machine: app-01
      init: true
      user: root
      timeout_seconds: 300
      run: |-
        #!/bin/bash
        /opt/bigint-lab/tasks/wait_ready.sh
  accessControl:
    canList: [anyone]
    canRead: [anyone]
    canStart: [anyone]
```

`wait_ready.sh` only polls, because init tasks retry forever. It checks readiness and must never provision anything. The checks:

- PostgreSQL accepts connections.
- The seed fingerprint exists.
- `make-files.py` has finished.
- Both Caddy upstreams are healthy.
- The fleet is sending traffic.
- `/version.json` reports version 1.

Tutorial tasks cannot `needs:` the playground's init task (found in 15million), so the graders check readiness themselves.

## 7. Acceptance criteria and release blockers

The tutorial is ready when:

1. A fresh session shows the bug in the UI: a seeded negative size, and `large-3GiB.bin` uploaded as −1.00 GiB. At the end, every file shows its true size: `large-3GiB.bin` shows 3.00 GiB, stored as `size_bytes = 3221225472`, and no `size` column is left.
2. The naive rewrite in §2 causes a visible, measured stall, and `lock_timeout` bounds the lock-queue demo in §3.
3. Following the tutorial exactly gives **zero fleet failures and zero contract errors** in every deploy window, from §3's successful deploy to the end. No `web@3` or `web@4` tab ever shows a wrong size. The seed fingerprint matches after the repair and after the drop.
4. In a fresh session, every task fails before its action and passes after it, and the hints name the real cause in each negative case the harness covers.
5. `checkpoint.sh` reaches every section from a fresh session, and `reset.sh` restores the starting state without manual repair.
6. All outputs in `index.md` come from the release run and match the published image.

**Block the release** if any of these happens:

- Deploys cannot be made failure-free under load.
- PostgreSQL 18's `NOT VALID` not-null method does not behave as documented, and the `CHECK` fallback is not yet written in its place.
- The sparse test and seed files fill the disk or the image, or the import path cannot avoid copying bytes.
- The seed size cannot show a stall in §2 while keeping §6 within budget.

## 8. Decisions

**Settled with the user on 2026-12-10:**

- The API starts with `size` only and gains `size_bytes`. Then the client sends both. `size` is removed only after the switch is confirmed (§4.8a).
- There are no feature flags. `size_bytes` stays NULL until a client sends it, and deploy order plus client-usage data replace the flags.
- The client works out the size and sends it, and the backend stores it without checking. Files over 2 GiB get wrong sizes, which the UI shows as negative numbers.
- The wrap is the simplest one available: one explicit `file.size | 0` in the client. TypeScript has no natural equivalent of Kotlin's `Int`, so the tutorial says plainly that this line stands in for it.
- The added sections (reproduction, naive rehearsal, lock-queue demo) stay. Free-tier limits are not a design constraint for now.
- Two sparse test files on the VM, uploaded from the Filedrop UI, replace headless Chromium.
- **The repair step reads the stored files** (§4.6). The backfill alone copies the wrong values, and some of them look right (4–6 GiB files), so step 6 compares every row since the limit was raised with `default_storage.size()`. The user turned down the simpler alternative, a 4 GiB cap with an arithmetic fix (`size + 2^32`), because it would lose the lesson about wrong values that look right.
- **Four client versions** (§3.4): `web@1` is the starter, `web@2` sends both fields, `web@3` reads `size_bytes`, and `web@4` stops sending `size`. Each one is a small change.
- **The "Upload from this VM" panel and import endpoint** (§3.3) stay, as a lab-only shortcut that keeps 3 GiB off the learner's connection. They live in the `labtools` app, which the learner does not edit.
- **Django 5.2 LTS and Python 3.14** (§3.7), per the LTS preference, instead of Django 6.1 and Python 3.15.
- **Simulated traffic in Go** (§3.4) as lab machinery, while the app stays Python and TypeScript.

No design decisions remain open. What is left are Phase A's measurements and checks (§6), which may still change numbers or force a recorded fallback.

## References

- 15million reference implementation: `/home/adam/projects/15million` (`tutorials/15-million-web-servers-on-one-vm/index.md`, `LEDGER.md`, `tasks/grading.py`, `playground/iximiuz/`), and its plan `15_MILLION_WEBSERVERS_PLAN.md`.
- iximiuz authoring rules installed in that repository: `.agents/rules/labctl-*.md`. Tutorial sample: `https://raw.githubusercontent.com/iximiuz/labs-content-samples/refs/heads/main/sample-tutorial/index.md`.
- PostgreSQL 18: [release notes](https://www.postgresql.org/docs/18/release-18.html) (NOT NULL constraints in `pg_constraint`, `NOT VALID` not-null constraints), [`ALTER TABLE`](https://www.postgresql.org/docs/18/sql-altertable.html) (lock levels, `SET NOT NULL`, `VALIDATE CONSTRAINT`), [explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html), [numeric types](https://www.postgresql.org/docs/18/datatype-numeric.html) (integer ranges, out-of-range errors).
- Django 5.2: [migration operations](https://docs.djangoproject.com/en/5.2/ref/migration-operations/) (`SeparateDatabaseAndState`, `RunSQL`), [PostgreSQL operations](https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/operations/) (`AddIndexConcurrently`), [non-atomic migrations](https://docs.djangoproject.com/en/5.2/howto/writing-migrations/#non-atomic-migrations), [`QuerySet.update()`](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#update), [file storage API](https://docs.djangoproject.com/en/5.2/ref/files/storage/) (`Storage.size()`).
- ECMAScript: bitwise operators convert operands with `ToInt32`; `Number.MAX_SAFE_INTEGER` is 2^53 − 1.
- Version sources (checked 2026-12-10): endoflife.date (Django, PostgreSQL, Python, Node.js, Go, Ubuntu, React), PyPI, the npm registry, Caddy's GitHub releases.
