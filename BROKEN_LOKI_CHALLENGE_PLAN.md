# Broken Loki Challenge: iximiuz Labs plan

**Status (2026-12-10).** Plan settled; nothing built yet. The user decided on 2026-12-10 that:
- they run the image builds;
- there are two VMs;
- the learner logs in as a namespace-scoped on-call user, with guard rails;
- destroying the data fails the attempt;
- passing means Loki works again with all its data and with retention that fits the volume, and nothing grades the order;
- the replay tab comes after the first review;
- the source isn't credited;
- the name is `loki-stopped-working`.

The rows still marked *proposed* in §2 are technical choices that the spikes in §11 confirm or replace. §13 has one remaining note.

The challenge comes from an interview question shared on LinkedIn (screenshot saved as `~/Downloads/Screenshot_20261210_124611_LinkedIn.jpg`):

> "We have a Loki installation in a Kubernetes cluster. It stopped working. Find out why, and tell me step by step what you do."
>
> Then I listen to the order. The first step I expect is a boring one. Look at the namespace, look at the pods. One of them is in a crash loop. The candidate reads its logs, and somewhere in there is the line 'no space left on device'. From there it should go quickly, because Loki writes its data to a persistent volume and the volume is full.

The challenge rebuilds that situation on a real k3s cluster. The learner diagnoses it in the order the interviewer listens for, fixes it without losing logs, and makes sure it can't happen again. The reference for layout, the custom rootfs, building and publishing is `/home/adam/projects/iximiuz-challenges/graphql-vuln-lab` (§9).

---

## 1. What the learner experiences

The learner gets a workstation (`dev-machine`) with `kubectl`, `helm`, `k9s` and `logcli`, all pointed at a one-node k3s cluster they can't log in to directly. They connect as an on-call engineer: they can read the whole cluster and administer the `monitoring` namespace, but they aren't cluster-admin (§8.5). The text gives them only the interviewer's prompt: Loki stopped working; find out why, and get it working again without losing the logs it holds.

**What passes (decided 2026-12-10):** three things.
1. Loki works again.
2. It still has all its data.
3. Its retention fits the volume, so it won't fill up again.

Nothing grades the order or the method. The path below is the reference, which the solution teaches and the later replay tab (§8.6) shows beside the learner's own steps.

| Step | The learner | What they see |
| --- | --- | --- |
| 1. Find the namespace | `kubectl get ns`, or `helm list -A` | `monitoring`, `logging`, `shop`, `openebs` |
| 2. Look at the pods | `kubectl get pods -n monitoring` | `loki-0` in `CrashLoopBackOff` with a rising restart count. In `logging`, `alloy-xxxxx` is `Running`, and its logs show failed pushes to Loki (a symptom, not the cause). |
| 3. Read the logs | `kubectl logs loki-0 -n monitoring --previous` | A line with `no space left on device` and a path under `/var/loki` |
| 4. Find the volume | `kubectl describe pod loki-0`, or the StatefulSet's `volumeMounts` | `/var/loki` is the `storage` volume, which is PVC `storage-loki-0` (512Mi) |
| 5. Confirm it's full | A throwaway `busybox` pod that mounts the same claim (read-only, as the policy requires) | 100% used, almost all of it under `chunks/`. The Loki image is distroless, so `kubectl exec` into it has no shell. |
| 6. Make room | Check the StorageClass, see `allowVolumeExpansion: true`, and expand the PVC | The CSI resizer grows the volume, and Loki starts on its next restart (or at once after `kubectl delete pod loki-0`) |
| 7. Stop it recurring | The third check's hint says how fast the volume fills: "at about 16 MiB a day, it is full again in about 32 days". Read the Loki config and see that the compactor never deletes anything. Choose a retention period that fits the volume, set it in the team's Helm values (`~/platform/loki/values.yaml`), and `helm upgrade`. | Loki restarts with retention on. If `delete_request_store` is missing, Loki refuses to start and says why: one more log line to read. Disk usage doesn't drop at once, because the compactor waits `retention_delete_delay` (2 h by default) before deleting. |
| 8. Check it end to end | `logcli`, through `kubectl port-forward` | New logs arrive, and the logs from before the outage are still there |

By the end, the learner can:

- start from the namespace and pods, and read a crash-looping container's **previous** logs;
- trace an error path to the volume mount, the PVC, the PV and the StorageClass;
- inspect a volume whose own container has no shell;
- expand a PVC online, and say when that is and isn't possible;
- explain why Loki fills its volume with retention left off, and size a retention period from the daily volume of logs and the space available;
- name the fixes that lose data (deleting the PVC, deleting the WAL) and why an interviewer would push back on them.

The order is the point of the interview question, but it isn't graded. The text suggests noting each step, and the editorial solution walks through the reference order with the reasoning at each step. The replay tab (§8.6), built after the first review, shows learners the order of their own `kubectl` calls as feedback only.

## 2. Decisions

| Decision | Status |
| --- | --- |
| A `kind: challenge` on a custom playground. Custom rootfs images pre-install everything so the session starts fast and needs no downloads at boot. | decided |
| `graphql-vuln-lab` is the reference for the Dockerfile pattern, systemd units, manifest, build script and `publish.sh` (§9). | decided |
| The first draft is pushed to iximiuz Labs (author-private) and reviewed with the `labs-review-challenge` skill. Its blockers are fixed before the challenge goes public (§12). | decided |
| The scenario follows the screenshot: Loki on Kubernetes, a crash loop, `no space left on device` in the logs, and a full persistent volume. | decided |
| Two VMs: a learner workstation `dev-machine` and a hidden k3s node `cplane-01` (`noSSH`). Both are one playground. | decided |
| The user runs every image build (`publish.sh`, which calls `docker build`). The implementing agent prepares the sources, hands over, and does everything else on playgrounds, as the labctl rules require (§9). | decided |
| A fix that destroys Loki's existing data fails the attempt for good (§8.5). | decided |
| Guard rails make the common ways of destroying the data impossible: the learner is a namespace-scoped on-call user, and admission policies protect the volume (§8.5). Detection stays as the backstop for what they can't cover. | decided |
| Passing means Loki works again, has all its data, and has retention that fits the volume. The order, the method and the diagnosis aren't graded (§5). | decided |
| The retention check is a projection, not a wait: daily log volume × retention period must fit in 80% of the volume. Its hint gives the fill rate, which points the learner at retention once Loki is back (§5). | decided |
| No credit for the source post. | decided |
| Loki is the official Helm chart in SingleBinary mode with filesystem storage, so `helm list`, `helm get values` and `helm upgrade` work as they would at work. | proposed |
| Storage is OpenEBS LVM LocalPV with `allowVolumeExpansion: true`, so expanding the PVC is the main fix, as it would be on a cloud StorageClass. Fallback in §11 (S2). | proposed |
| The volume is full of **real Loki data**: 30 days of shop logs, generated when the image is built and restored at boot. | proposed |
| Two per-session canary log lines are ingested before the disk fills: one flushed to storage, one left in the WAL. The checks use them to catch fixes that throw data away (§8.5). | proposed |
| Alloy collects pod logs. No Grafana: the interview is about `kubectl`, and leaving Grafana out keeps the node small. | proposed |
| Three verification tasks: Loki serves logs, the logs from before the outage are still there, and retention fits the volume. No user-input tasks (§5). | decided |
| Graders and the canaries live on the hidden node. | proposed |
| The "your investigation, in order" replay tab is built after the first review passes, as ungraded feedback (§8.6). | decided |
| Name `loki-stopped-working`. The title keeps the imperative the authoring rules ask for: "Find Out Why Loki Stopped Working". | decided |

## 3. The broken state

### 3.1 What is in the cluster

```text
dev-machine (learner, 172.16.0.5)          cplane-01 (k3s server, 172.16.0.2, noSSH)
  kubectl, helm, k9s, logcli (as oncall)     k3s v1.37.3, single node
  ~/platform/   the team's deploy repo       ns monitoring: loki-0 (StatefulSet, CrashLoopBackOff)
    loki/values.yaml                         ns logging:    alloy (DaemonSet, Running, push errors)
    alloy/values.yaml                        ns shop:       checkout, cart, payments (Go log generator)
    charts/*.tgz                             ns openebs:    lvm-localpv controller + node plugin
    README.md  (how the team deploys)        blank 3 GiB disk -> VG lokivg -> LV for storage-loki-0 (512Mi, ext4)
                                             /opt/loki-lab/   setup scripts, graders, history tarball
```

- The `shop` apps log JSON at a low, steady rate, set so that a day of logs takes about as much disk as a day of the baked history (about 16 MiB a day). Their stream labels match the history's, so old and new data look like one history, and the fill rate the retention check uses is the real one.
- `local-path`, `traefik` and `servicelb` are disabled, so `openebs-lvm` is the only StorageClass and nothing else competes for the node.
- `~/platform/README.md` says how the team deploys: `helm upgrade --install loki charts/loki-7.7.0.tgz -n monitoring -f loki/values.yaml`. Its `values.yaml` sets SingleBinary mode, filesystem storage, `auth_enabled: false`, the schema, and `singleBinary.persistence` (512Mi on `openebs-lvm`). It doesn't mention retention, because nobody configured it. That is the root cause.

### 3.2 How the volume ends up full

Kubernetes, Helm and the data come from the image, so boot only applies them. Tasks are edge-triggered and a failing init task retries every second, so the one-time work runs in a systemd oneshot with a done-marker for each stage. The init task only waits and checks, which is the pattern graphql-vuln-lab moved to in its v2.

```text
cplane-01 boot
  loki-lab-vg.service       (Before=k3s) pvcreate/vgcreate lokivg on the blank disk
  k3s.service               base image; imports the baked airgap images
  kubeconfig-setup.service  base image; copies the kubeconfig to dev-machine
  loki-lab-setup.service    oneshot, After=k3s; each stage skips itself if its marker exists
     1  helm install lvm-localpv; apply StorageClass openebs-lvm (ext4, allowVolumeExpansion)
     2  helm install alloy; apply the shop Deployments
     3  create PVC storage-loki-0 with the chart's labels; LVM creates the LV
        node side: mkfs.ext4 the LV, mount it, untar the history, unmount
     4  helm install loki   (the StatefulSet adopts the existing PVC by name)
     5  wait for /ready; push the stored canary; POST /flush and wait until it is in a chunk
     6  push the WAL canary; no flush, so it stays in the WAL
     7  push a burst of current logs until Loki's writes fail with ENOSPC
     8  delete pod loki-0; wait for CrashLoopBackOff with ENOSPC in the --previous logs
     9  apply the guard rails (§8.5); hand the on-call kubeconfig to dev-machine
    10  record the PV name, the LV UUID and both canaries in /var/lib/loki-lab/ (root only);
        write /var/lib/loki-lab/scenario-ready
examiner init task (cplane-01)  wait_scenario.sh: waits for the marker, checks the baseline, prints the canaries
```

Why it is built this way:

- **Node-side restore (stage 3)** leaves nothing for the learner to find: no restore Job, no init container and no events. The PVC looks as though the StatefulSet created it. Spike S7 has to confirm that lvm-localpv mounts an LV that is already formatted, without formatting it again.
- **Two canaries (stages 5 and 6).** The stored canary sits in a chunk file, like the rest of the history. The WAL canary exists only in the WAL, like the logs Loki received just before it failed. A correct fix keeps both, because Loki replays its WAL once it has room. Wiping the volume or deleting the PVC loses both, and deleting `wal/` to free space loses the WAL canary. The interviewer would reject all three (§8.5).
- **Deleting the pod (stage 8)** is the stand-in for "the pod restarted overnight". The learner just sees restarts. Spike S1 decides whether this step is needed, or whether Loki exits on its own when the WAL can't be written.
- **Guard rails go on last (stage 9).** The setup itself needs cluster-admin, so it applies the restrictions only after the scenario is built.

The baked history is timestamped at build time, so by the time of a session it is weeks or months old. That doesn't matter: no check depends on its age, and once retention is on, the compactor deletes it, as it should. A learner who queries old logs will see a gap between the build date and today. That is a known, minor realism gap. It does mean "the volume's span of dates" overstates how long the data took to accumulate, so the retention check's hint states the daily rate rather than leaving the learner to work it out from dates.

**Retention and the canaries.** Retention never removes the canaries, for three reasons:
- They are timestamped at session start. Loki's shortest allowed retention period is 24 h (S10 confirms this), so no valid setting reaches them within a session.
- The compactor only deletes after `retention_delete_delay`, which is 2 h by default.
- The retention check `needs` `verify_logs_kept`, so the data check has already completed before retention matters, and a completed task never runs again.

What retention does delete is the old baked history, which is what it is for.

## 4. What counts as a fix

The checks grade the outcome, not the commands or their order. Any route that gets Loki serving with all its data, with a retention period that fits the volume, passes. In the examples below the volume was expanded to 1Gi, and the history fills about 16 MiB a day.

| Learner action | Result |
| --- | --- |
| Expand the PVC, then restart or wait out the back-off | Serving ✓, logs kept ✓. The third check fails with the hint "at about 16 MiB a day, this volume is full again in about 32 days". |
| Then enable retention (for example 7 or 14 days) in `~/platform/loki/values.yaml` and `helm upgrade` | Won't happen again ✓: **passes** |
| Enable retention that doesn't fit, for example 90 days on 1Gi | ✗, with the hint "keeping 90 days at about 16 MiB a day needs about 1.4 GiB; the volume has 1 GiB" |
| Set `retention_period` but not `compactor.retention_enabled` | ✗, with the hint "a retention period is set, but the compactor isn't applying it" (a classic gotcha) |
| Enable retention by editing the `loki` ConfigMap with `kubectl` and restarting the pod | ✓, because the check reads Loki's live config and keeps it simple. The solution explains that the team's next `helm upgrade` would undo this, and why the Helm values are the right place. |
| Delete the PVC or its PV | Blocked by policy (§8.5). If it gets through anyway, logs kept ✗ **for good**. |
| Wipe the volume, or delete `wal/`, from a debug pod | Blocked: other pods may only mount the claim read-only (§8.5). If it happens some other way, logs kept ✗ **for good**. |
| Reach the node (`kubectl debug node/...`, hostPath pods) | Blocked by Pod Security `baseline` and RBAC (§8.5) |
| Make Loki itself destroy the data, for example with an init container in the StatefulSet that deletes files | Not blocked. Detection catches it: logs kept ✗ **for good**, with the message "logs from before the outage are gone". The learner restarts the challenge. |
| Reinstall Loki without persistence, or point it at another volume | The data is still on the original volume, so this is recoverable. Logs kept ✗ with the hint "Loki isn't using the volume that holds its data", without failing for good. |
| Delete the oldest chunk files by hand to make room | Blocked by the read-only rule. The solution covers it as an emergency measure on a real cluster, with its cost. |
| Raise `singleBinary.persistence.size` in the Helm values | `helm upgrade` probably fails because StatefulSet `volumeClaimTemplates` are immutable. Spike S5 checks this on 1.37. Either way it is a teaching point in the solution. |
| Ask for more than the volume group holds (for example `10Gi`) | The resize fails with an LVM capacity error on the PVC: another thing to read |
| Scale Loki to 0, or uninstall it | Serving ✗ |

## 5. Tasks and grading

Passing means exactly three things (decided 2026-12-10): Loki works again, it has all its data, and its retention fits the volume. There are no user-input tasks, and no checks on the diagnosis or the order. Multi-machine, so every task names its `machine:`. All of them run on the hidden `cplane-01`, as cluster-admin.

| Task | Kind | Passes when | Baseline guard and hints |
| --- | --- | --- | --- |
| `init_scenario_ready` | init | The setup marker exists, `loki-0` is in `CrashLoopBackOff`, its `--previous` logs contain `no space left on device`, the volume is at least 99% used, and retention is off in the rendered config. Prints only the two canary tokens, as `<stored>:<wal>`. | It guards the negative baselines of all three checks: Loki can't serve, neither canary can be queried, and retention is off. `timeout_seconds: 300`, because the setup builds the scenario (long task). |
| `verify_loki_serving` | check | The StatefulSet is 1/1 ready, `/ready` is `ready`, and a unique line pushed now can be queried back within 10 s | Dynamic hints name only the failing layer, in symptom terms: "loki-0 isn't ready", "Loki rejected a test push", "a test line couldn't be read back". |
| `verify_logs_kept` | check | Both canaries can be queried | Needs `verify_loki_serving`. `failcheck:` fails for good only when the data is provably gone (§8.5). Otherwise a dynamic hint names what's missing. |
| `verify_wont_happen_again` | check | Loki's live `/config` has `compactor.retention_enabled: true` and a `limits_config.retention_period` of at least 24 h, and `retention_days × DAILY_BYTES ≤ 0.8 × capacity`. `DAILY_BYTES` is measured during the history bake; `capacity` is the PVC's current `status.capacity`. | Needs `verify_logs_kept`. Dynamic hints, one per case: retention off ("at about 16 MiB a day, this volume is full again in about N days", where N = free space ÷ DAILY_BYTES); period set but not enabled; period too long for the volume (§4). |

Notes:

- **Hints from the start.** `hintcheck:` output appears while a task is failing, which is from the very start. `verify_loki_serving` therefore describes only symptoms the learner can see for themselves, never the cause. `verify_logs_kept` can't run until Loki serves, so its hints can mention lost logs safely. `verify_wont_happen_again` waits for the data check, so its fill-rate hint appears only once Loki is back, and by then the learner already knows the cause. Those `needs:` gate on outcomes, not on the order of the learner's actions: retention set before the fix still counts as soon as Loki serves. The `#active` texts stay neutral ("Checking whether Loki serves logs again...", "Checking whether Loki can keep running from here..."). No visible text mentions disk, space, volume, PVC, storage or retention.
- **Why a projection.** Waiting for real deletion won't work in a session. The compactor deletes only after `retention_delete_delay` (2 h by default), and the live logs grow by well under 1 MiB an hour. So the check does the capacity sum an engineer would do. It is generous: on 1Gi, any period up to about 50 days passes, so learners don't need exact arithmetic, and the hint tells them the rate when they need it.
- **Fixing it needs the diagnosis.** Nothing in the text points at the volume, so a learner can only pass by finding the cause. That is how the challenge exercises what its title promises without grading the diagnosis.
- **Volume usage** is only read at baseline, from the kubelet summary API (`/api/v1/nodes/cplane-01/proxy/stats/summary`, the `pvcRef` named `storage-loki-0`). If lvm-localpv doesn't report volume stats (S2), the grader runs `df` on the node, where it already runs as root.
- **Graders** are short bash scripts in `/opt/loki-lab-tasks` (mode 0700). Each fails closed on empty or garbled responses, which is the lesson of `graphql-lab-poller-foot-guns`. If a challenge can add `startupFiles` to a named playground (S11), they move into the content as `__static__/tasks.tar.gz`. Then the reviewer can read them, and a grader fix needs only a content push, not a new image.
- **The canaries** reach the task as `x(.needs.init_scenario_ready.stdout)` through `env:`, following the authoring rule to prefer stdout. The file copies stay root-only on the hidden node. The graders run with cluster-admin on `cplane-01`, not as the learner's on-call user.

## 6. `index.md` outline

### 6.1 Frontmatter sketch

```yaml
title: Find Out Why Loki Stopped Working
description: |
  A Loki installation in a Kubernetes cluster has stopped working, and the team needs it
  back without losing the logs it already holds. Learn how to investigate a failing
  workload step by step, from the namespace down to the root cause.
kind: challenge
playground:
  name: <registered name, e.g. loki-stopped-working-1a2b3c4d>
difficulty: medium
categories: [kubernetes]          # add an observability category if the catalog has one
tagz: [loki, troubleshooting, persistent-volumes, helm]
createdAt: <first push>
updatedAt: <last push>
tasks:
  init_scenario_ready:
    machine: cplane-01
    init: true
    user: root
    timeout_seconds: 300
    run: /opt/loki-lab-tasks/wait_scenario.sh
  verify_loki_serving: { machine: cplane-01, run: ..., hintcheck: ... }
  verify_logs_kept:    { machine: cplane-01, needs: [verify_loki_serving, init_scenario_ready], env: [CANARIES=x(.needs.init_scenario_ready.stdout)], run: ..., failcheck: ..., hintcheck: ... }
  verify_wont_happen_again: { machine: cplane-01, needs: [verify_logs_kept], run: ..., hintcheck: ... }
```

Only `init_scenario_ready` sets `timeout_seconds`. Everything else is a sub-minute check.

### 6.2 Body

1. **The ask.** A short story: you're new on the platform team, and a colleague hands you the interviewer's prompt almost word for word. Loki in this cluster stopped working. Find out why, get it working again without losing the logs it already holds, and make sure the same thing doesn't happen next month. Noting each step as you go is suggested, not checked; the solution walks through the order an interviewer listens for.
2. **Your workstation.** `dev-machine` has `kubectl`, `helm`, `k9s` and `logcli`, logged in as the on-call user: read access to the whole cluster, admin in `monitoring`. The node isn't reachable directly, just as a managed cluster's nodes often aren't. The team deploys Loki with Helm from `~/platform`.
3. **The checks:** `verify_loki_serving`, `verify_logs_kept`, then `verify_wont_happen_again`.
4. **Hints**, collapsed, from method to place, never the copy/paste command:
   - "Hint 1: A pod that keeps restarting": the reason is usually in the logs of its *previous* container.
   - "Hint 2: The image has no shell": another pod can mount the same claim.
   - "Hint 3: Can it grow?": the StorageClass decides whether a claim can be expanded.
   - "Hint 4: Why did it happen in the first place?": by default Loki keeps everything forever. Read about the compactor in Loki's retention docs, then work out how many days of logs the space can hold.
5. **Done**: one short paragraph. No credit box for the source post, by the user's choice.

## 7. Solution files

- **`solution.md`** is the editorial, written as the interview answer in order. For each step it gives what was run, what it showed, and why it is the next step. After the fix, it covers the follow-up an interviewer would ask about. Why did the volume fill? How do you measure the daily volume and size a retention period from it? Why is enabling it through the Helm values better than editing the ConfigMap? It also covers the `retention_period` without `retention_enabled` gotcha, the `delete_request_store` requirement (S10), and why disk usage doesn't drop for a couple of hours (`retention_delete_delay`). It also covers the alternatives and their costs: deleting old chunks by hand, migrating to a new PVC, and why deleting the PVC or the WAL is the answer an interviewer pushes back on. It covers the Helm gotcha: the PVC was expanded with `kubectl`, the chart's `persistence.size` still says 512Mi, and how to reconcile them (spike S5). It closes with what the interviewer listens for. Per the authoring rules it never opens with "The key to this challenge is".
- **`.solution.sh`** runs on `dev-machine` as `laborant` and solves the challenge without interaction:

```sh
kubectl -n monitoring patch pvc storage-loki-0 --type merge \
  -p '{"spec":{"resources":{"requests":{"storage":"1Gi"}}}}'
kubectl -n monitoring wait pvc/storage-loki-0 \
  --for=jsonpath='{.status.capacity.storage}'=1Gi --timeout=120s
kubectl -n monitoring delete pod loki-0
# Retention that fits: 7 days x ~16 MiB/day ~= 112 MiB, well within 80% of 1Gi.
# Done through Helm, which also proves helm upgrade works for the on-call user (S12).
yq -i '.loki.compactor.retention_enabled = true
     | .loki.compactor.delete_request_store = "filesystem"
     | .loki.limits_config.retention_period = "168h"' ~/platform/loki/values.yaml
helm upgrade loki ~/platform/charts/loki-7.7.0.tgz -n monitoring -f ~/platform/loki/values.yaml
kubectl -n monitoring rollout status sts/loki --timeout=180s
```

It ends with `examinerctl task wait` for each task if `examinerctl` on `dev-machine` can wait on `cplane-01` tasks (S9). If it can't, the review's `labctl playground tasks --wait` covers that part.

## 8. Playground and rootfs

### 8.1 Manifest sketch

```yaml
kind: playground
# Registered name: labctl appends an id on `playground create`. Keep it here.
name: loki-stopped-working
base: flexbox
title: Broken Loki on k3s
playground:
  networks:
    - name: local
      subnet: 172.16.0.0/24
  machines:
    - name: dev-machine              # the name the base kubeconfig-setup.service copies to
      users:
        - name: root
        - name: laborant
          default: true
          welcome: |
            Your workstation. kubectl, helm, k9s and logcli are set up for the
            cluster. The team's deployment files are in ~/platform.
      drives:
        - source: oci://ghcr.io/lpmi-13/loki-lab-rootfs:v1-dev
          mount: /
          size: 20GiB
      network: { interfaces: [ { address: 172.16.0.5/24, network: local } ] }
      resources: { cpuCount: 2, ramSize: 2GiB }
    - name: cplane-01
      noSSH: true
      users: [ { name: root }, { name: laborant, default: true } ]
      drives:
        - source: oci://ghcr.io/lpmi-13/loki-lab-rootfs:v1-cplane
          mount: /
          size: 20GiB
        - size: 3GiB                   # blank disk for the LVM volume group (S3)
      network: { interfaces: [ { address: 172.16.0.2/24, network: local } ] }   # base k3s has --tls-san 172.16.0.2
      resources: { cpuCount: 2, ramSize: 4GiB }
  tabs:
    - { id: terminal-dev-machine, kind: terminal, name: dev-machine, machine: dev-machine }
  initTasks: { ... same readiness wait as the challenge ... }
  accessControl: { canList: [owner], canRead: [owner], canStart: [owner] }   # anyone at release (§12)
```

The total is 4 vCPU and 6 GiB, inside the free-tier caps the Credential Incident plan cites (5 vCPU and 8 GiB in total, 2 vCPU and 4 GiB per VM). The free-tier limits changed around 2026-11-25 and `--as-free-tier-user` may no longer reflect them, so recheck a real free-tier play before release.

### 8.2 Images

Both images are tags in **one** ghcr package, so the user only has to make one package public: new packages start private, and there is no API to change that.

| Image | Base | Adds |
| --- | --- | --- |
| `loki-lab-rootfs:vN-cplane` | `ghcr.io/iximiuz/labs/rootfs:ubuntu-k3s-server-e7654904` (k3s v1.37.3+k3s1, kubectl, `kubeconfig-setup.service`; built 2026-12-08) | `lvm2`, pinned Helm, `/etc/rancher/k3s/config.yaml` (disable traefik, servicelb, local-storage), airgap image tarballs in `/var/lib/rancher/k3s/agent/images/`, charts and values in `/opt/loki-lab/`, the history tarball, setup scripts, systemd units, graders |
| `loki-lab-rootfs:vN-dev` | `ghcr.io/iximiuz/labs/rootfs:ubuntu-k3s-dev-machine-e7654904` (kubectl, helm, k9s, krew, nerdctl) | `logcli` (sha256-pinned), `~/platform` (README, values, chart tarballs), pinned Helm if the base's isn't current |

Airgap images, each pinned by digest and saved with `crane pull` in a builder stage (no Docker-in-Docker): Loki, Alloy, lvm-localpv and the CSI sidecar versions its chart pins, busybox for debug pods, the shop image, and the k3s system images (`k3s-airgap-images-amd64.tar.zst` for v1.37.3+k3s1, unless the base already has them; check in S8). Boot then pulls nothing.

The **shop image** is a static Go binary added to `gcr.io/distroless/static` with `crane append`, in a builder stage.

The **history bake** is a builder stage. It runs the Loki 3.7.11 binary in the background, using the config the chart renders from `values.yaml` (taken from `helm template` in an earlier stage). The only differences are `reject_old_samples: false` and higher ingestion limits. `history-gen` (Go) pushes 30 days of shop logs, with the same stream labels Alloy produces, until the chunks reach the target size. It writes in a steady daily rhythm, and records the bytes per day on disk as `DAILY_BYTES` in `/opt/loki-lab/expected.env`. The retention check and the `shop` generator's live rate both use that value. The stage then flushes, stops Loki cleanly, and tars `/var/loki` without `wal/` and `compactor/`. Copy the result into the final image **early**, so script edits don't rebuild or re-upload that layer.

Carried over from earlier labs:

- Run `chmod -R go-w` on the sources before the build. A umask of 0002 reaches `/etc` through `COPY`.
- Don't use k3s's auto-deploy directory. It re-applies on restart and would undo the learner's fix. Install once from the setup service.
- Use a new tag for every publish. The platform caches by tag.
- End each Dockerfile with self-checks (`command -v`, `test -f`), as graphql-vuln-lab's does.

### 8.3 Resources and cold start

| Item | Estimate | Measured in |
| --- | --- | --- |
| `cplane-01` image | ~2 GiB (877 MiB base + ~600 MiB airgap + ~500 MiB history) | S8 |
| `dev-machine` image | ~1.05 GiB | S8 |
| `cplane-01` memory at peak | ~1.5 GiB of 4 GiB (k3s, Loki at a 512Mi limit, Alloy, lvm-localpv, shop) | S8 |
| Start to `init_scenario_ready` passed | **target ≤ 2 min** with the image cached on the host; the first pull adds more (11.5 GiB took ~90 s on 2026-11-05) | S8 |

If the target is missed, first trim the airgap set, then shrink the history. Only after that, consider pre-baking k3s state built on a playground: shared certificates, and a lot more machinery.

### 8.4 Session length

A learner needs 25 to 40 minutes after boot, which fits a 60-minute free-tier play. An open web terminal counts as activity for the idle limit. Port-forwards and `labctl` traffic don't.

### 8.5 Protecting the data

**Decided:** a fix that destroys Loki's existing data fails the attempt. The user would rather the data couldn't be destroyed at all, but blocking every path is brittle. So the design has two layers: guard rails make the common paths impossible, and detection catches whatever gets past them.

**Guard rails (decided 2026-12-10).** These use only built-in Kubernetes features, with no webhook server:

1. **The learner isn't cluster-admin.** At the end of setup, `cplane-01` issues a client certificate for user `oncall` through the CSR API and hands that kubeconfig to `dev-machine`. That replaces the base image's admin handoff, which gets masked. `oncall` has the built-in `view` role cluster-wide, plus read access to nodes, PersistentVolumes and StorageClasses, plus `admin` in `monitoring`. It gets no `nodes/proxy`, no admission policies, and no write access to `logging` (where Alloy runs). Without this layer, the learner could simply delete the policies below. An on-call engineer with namespace admin is also a realistic seat for this incident.
2. **A ValidatingAdmissionPolicy, `protect-loki-volume`,** denies:
   - `DELETE` of PVC `storage-loki-0` and its PV;
   - any pod other than the StatefulSet's `loki-0` that mounts `storage-loki-0` without `readOnly: true`. Learners can still inspect the volume with `df` and `du`; they can't delete from it.

   The denial message is realistic ("blocked by policy protect-loki-volume: this claim holds the team's only copy of its logs"). It only appears after the learner has found the volume, so it gives nothing away.
3. **Pod Security `baseline` is enforced on `monitoring`.** That rules out hostPath, hostPID and privileged pods, so `kubectl debug node/...` and hostPath tricks fail. Alloy needs hostPath, so it moves to its own `logging` namespace, which the learner can read but not change.
4. **Cluster-admin stays on `cplane-01`,** for the setup service and the graders.

What the guard rails can't block: `oncall` administers `monitoring`, so it can edit the Loki StatefulSet or the Helm values so that Loki itself deletes or ignores its data (an init container running `rm`, a different storage path, persistence turned off). Blocking that would also block the legitimate `helm upgrade`. Those paths are rare and deliberate, and detection covers them.

Cost and risk: `helm upgrade` has to work for a namespace admin, so the Loki chart must create no cluster-scoped objects. That means turning off the rules sidecar and its ClusterRole, and possibly setting `rbac.namespaced`. Spike S12 checks every step of the solution under `oncall`. If the guard rails turn out to be brittle, drop layers 1 to 3 and rely on detection alone. The decided behaviour doesn't change.

**Detection (decided).** It uses the two canaries from §3.2. `verify_logs_kept` passes once Loki serves both. Its `failcheck:` fails the attempt for good only when the data is provably gone:

- the original LV (its UUID is recorded at setup) no longer exists, or isn't bound to `storage-loki-0`; or
- Loki is ready and `loki-0` mounts the original PV, but the stored canary has been missing for 60 s (the volume was wiped), or the WAL canary has (the WAL was deleted).

The 60-second window allows for WAL replay. If Loki serves from some other volume, the data may still be on the original one, so the task keeps failing with a hint and doesn't fail for good. One known false positive remains: a learner who changes Loki's storage paths while staying on the original volume would fail for good. That is unlikely enough to accept, and the review may say otherwise.

`cplane-01` is also `noSSH` with no tab. As in the Credential Incident plan, that keeps spoilers (the setup scripts, the graders) out of casual reach. The guard rails close the node route that cluster-admin would have had.

### 8.6 Later: "your investigation, in order"

**Why.** The interviewer grades the order. The challenge's tasks can only see the end state, so a learner who patches the PVC by guesswork and one who reads the logs first both pass, and neither finds out how their process compares. The replay gives that feedback without grading it.

**How.** Almost every `kubectl`, `helm` and `k9s` action is a Kubernetes API request, and the API server can record each one in an audit log. Each record has the time, the user, the verb, the resource and subresource, the namespace and name, the request URI with its query string (so `kubectl logs --previous` shows as `pods/log?previous=true`), and the user agent.

1. **Record.** Two k3s `kube-apiserver-arg` flags (`audit-policy-file`, `audit-log-path`), and a policy that logs only user `oncall` at Metadata level. The guard rails' `oncall` identity makes that filter exact. Without the guard rails, filter on the source IP `172.16.0.5` instead. System components and the graders produce no records, so the log stays small.
2. **Interpret.** A small Go service on `cplane-01` tails the log and turns requests into steps:
   - one `kubectl describe` is a get plus a list of events;
   - `helm upgrade` is a burst of requests that becomes "helm upgrade loki (revision 2)";
   - `k9s` and `kubectl get -w` watches become one "watched ..." line.
3. **Show.** An `http-port` tab, "Your investigation", lists the steps with times since the session started. For example:

   ```text
   0:00:12  listed namespaces
   0:00:20  listed pods in monitoring
   0:00:41  read logs of loki-0 (current container)
   0:00:55  read logs of loki-0 (previous container)       <- the line was here
   0:01:30  described pod loki-0
   0:02:05  read pvc storage-loki-0
   0:02:40  created pod inspect-storage (mounts storage-loki-0 read-only)
   0:04:10  read storageclass openebs-lvm
   0:04:25  patched pvc storage-loki-0 (spec.resources.requests.storage)
   0:06:50  helm upgrade loki (revision 2)
   ```

   Once `verify_wont_happen_again` (the last check) passes, the tab adds the reference order beside it, with a few plain observations: "you changed something before reading the previous logs", "you restarted loki-0 four times before reading its logs", "you checked the StorageClass before expanding the claim". Before that point it shows only the learner's own steps, because the reference order would be a spoiler. The grader writes a `solved` marker when it passes, and the service reads it.

   **Feedback only (decided 2026-12-10).** Nothing in the replay affects passing: no score, no verdict, and no task reads it. The observations describe what happened and never call it right or wrong.

**Limits.** The replay sees only what goes through the Kubernetes API. It misses `df` typed inside a debug pod's shell (that appears as one "opened a shell in ..." step), reading `~/platform/values.yaml`, and anything typed on `dev-machine` alone. It records what was done, not why. The tab says so, so nobody reads it as a full transcript.

**Cost.** About 300 to 500 lines of Go plus tests, the mapping from requests to steps, the audit policy, two k3s flags, and a tab. It is ungraded, so it can't break the grading. Its risks are noise (mapping helm bursts well) and whether an `http-port` tab works on a `noSSH` machine (S13). Build it after the first review passes, then review again.

## 9. Repository and publish flow

A new repository, `/home/adam/projects/iximiuz-challenges/loki-stopped-working/`, laid out the way the `labs-content` skill expects, so `/labs-review-challenge <name>` finds the content folder by itself:

```text
challenges/loki-stopped-working/   index.md, solution.md, .solution.sh   (pushed with labctl)
playground/iximiuz/   Dockerfile.cplane, Dockerfile.dev, manifest.yaml, build-rootfs-image.sh,
                      publish.sh, test_publish.py, image/ (units, k3s config, setup scripts)
cluster/              lvm-localpv, alloy and loki values; StorageClass; shop manifests
platform/             what becomes ~/platform on dev-machine
tasks/                grader scripts
cmd/shop, cmd/history-gen, go.mod, go.sum
docs/spike-results.md
.claude/, .labctl-skills.json   from `labctl skills install --agent claude` (authoring + playgrounds)
README.md
```

What is reused from graphql-vuln-lab, and what changes:

| graphql-vuln-lab | This challenge |
| --- | --- |
| One image `FROM rootfs:ubuntu-24-04` | Two tags in one package, `FROM` the matching iximiuz k3s images of one release |
| `publish.sh`: build and push → `playground update` → `content push` of a staged copy; bumps one `:vN` and writes the manifest only after success | Same three steps. Bump `vN-cplane` and `vN-dev` together, require both to have the same N, and push `challenges/<name>` directly with no staging. Extend `test_publish.py` with these cases. |
| `index.md` at the repository root | `challenges/<name>/index.md`, the labctl convention |
| Local validation harness (`harness/validate.sh`) | None. All testing happens on playgrounds, as the labctl authoring rules require. |
| No `.solution.sh` | `.solution.sh`, which the review skill runs twice |
| Graders readable on the learner's VM | Graders on the hidden node |

**Who runs what (decided 2026-12-10).** The user runs `publish.sh`, because it calls `docker build` and the labctl rules forbid local builds. The implementing agent never runs it. It prepares the sources, says when a build is due, and takes over again once the new tag is live. Everything else follows the labctl rules: spikes and tests run on playgrounds through `labctl ssh`. Content-only changes (`index.md`, the solution files, and graders too if S11 moves them into the content) go up with `labctl content push` and need no image build. That keeps the hand-offs to the changes that really touch an image. `publish.sh` gets a `--content-only` flag that skips the build and the playground update, for when the user wants to push everything at once.

## 10. Versions

The rule is the newest LTS line where a project has one, and otherwise the latest stable release. None of these projects has an LTS line. Checked 2026-12-10.

| Component | Version | Note |
| --- | --- | --- |
| k3s / Kubernetes | v1.37.3+k3s1 | Latest stable k3s (2026-12-02), and what base release `e7654904` ships. v1.37.4 is at rc1. |
| Base rootfs | `ubuntu-k3s-server-e7654904`, `ubuntu-k3s-dev-machine-e7654904` | **Exception:** Ubuntu 24.04 LTS, not 26.04, because iximiuz builds its k3s images only on 24.04. Building k3s on `ubuntu-26-04` would lose the platform's kubeconfig handoff. |
| kubectl | 1.37.3 | From the base images |
| Helm | v4.3.3 | 2026-12-06. Pin it in both images unless the base already ships it. |
| Loki | 3.7.11 | 2026-11-27. **Recheck before building:** 4.0.0 is at rc.6 and may be GA by then; its config changes would affect the history bake and the retention keys. |
| Loki Helm chart | 7.7.0 | Newest `helm-loki-*` tag. Its `appVersion` is 3.6.20, so set the image tag to 3.7.11 in values. If 3.7 misbehaves with this chart (S1), fall back to 3.6.23. |
| logcli | 3.7.11 | Matches Loki |
| Alloy | v1.22.1 | Released 2026-12-10. Chart `alloy-1.16.1`; confirm which app version it pins. |
| OpenEBS LVM LocalPV | v1.10.1 | 2026-09-09. Kubernetes 1.37 support is unverified (S2). |
| Go | 1.27.5 | For `shop` and `history-gen` |
| busybox | 1.38.0 | For debug pods; pinned by digest |

## 11. Spikes

All spikes run on **stock** playgrounds through `labctl ssh`, one call at a time. None needs a custom image, and the results go in `docs/spike-results.md`.

| # | Question | Pass | Fallback |
| --- | --- | --- | --- |
| S1 | What does Loki 3.7.11, with the chart's SingleBinary config, do on a full volume, both at runtime and at startup? | It exits at startup with a line containing `no space left on device` that `--previous` shows. Record the exact line and which module fails. | If it never exits, find which module's startup write fails (compactor working directory, WAL segment, TSDB head) and make sure the config enables it. Don't add a contrived liveness probe. |
| S2 | Does lvm-localpv v1.10.1 run on an iximiuz VM with k3s 1.37? Do `dm_mod` and `lvm2` work? Does online expansion grow the filesystem while a crash-looping pod holds the volume, and how long does it take? Does it report kubelet volume stats? | Expansion completes in under 60 s, and the stats show up in the summary API | A static `local` PV on a dedicated ext4 drive. That rules out expansion, so §4 changes to "make room by migrating to a bigger PV, or by deleting old data", and the difficulty goes up. |
| S3 | Does a manifest drive with only `size:` appear as a raw block device? | `lsblk` shows an unformatted `vdb` | A loop file on the root filesystem (needs the loop module) |
| S4 | Can `cplane-01`, while `noSSH`, deliver the `oncall` kubeconfig to `dev-machine`? `noSSH` withholds the platform's shared key, which the base service's `scp` relies on. | `dev-machine:~/.kube/config` works as `oncall` | Hand it over through init-task stdout (base64) to an init task on `dev-machine` |
| S5 | On 1.37, does `helm upgrade` with a larger `persistence.size` fail because `volumeClaimTemplates` are immutable, or does the StatefulSet controller resize the claim? | Either way, record it | Solution text only |
| S6 | What is the CrashLoopBackOff maximum delay on 1.37? | Record it | Solution text and the init wait only |
| S7 | Do chunks and index baked by a build-time Loki restore and query correctly in the cluster? Does lvm-localpv mount an LV formatted on the node without formatting it again? What size gives about 95% usage, and how long does the restore take? What is `DAILY_BYTES`, and does the live `shop` rate produce the same bytes per day once flushed? | The restored data can be queried with `logcli`, and the restore takes under 15 s | Generate the history at boot into a smaller volume (slower start), or restore through a short-lived pod in another namespace |
| S8 | Cold start: airgap import time, whether the base already has k3s system images, total time to the scenario on a first pull and with the image cached, and memory peaks | Within §8.3 | Trim images, then shrink the history |
| S9 | Can `examinerctl task wait` on `dev-machine` wait for a `cplane-01` task? | Yes | The solution script stops after its actions |
| S10 | What does Loki 3.7.11 need to start with retention on? Is `delete_request_store` required, and does chart 7.7.0 set it? Is 24 h the shortest `retention_period` it accepts? | Record the exact keys, the startup error and the minimum period. If periods under 24 h are accepted, the check keeps its own 24 h floor. | Hint and solution text only |
| S11 | Can a challenge that names a custom playground also add `playground.startupFiles` (for graders)? | A push with both works, and the files land on `cplane-01` | Keep the graders baked into the image |
| S12 | Does every step of `.solution.sh`, plus a read-only inspection pod, work as `oncall`? Does the policy deny what §8.5 says, with a readable message? Does `helm upgrade` of Loki chart 7.7.0 succeed as namespace admin once the sidecar ClusterRole is off? | All of these | Drop guard-rail layers one at a time, keeping detection |
| S13 | Does an `http-port` tab work on a `noSSH` machine? (Replay only.) | The tab loads | Serve the replay from `dev-machine`, fed over the private network |

S1, S2 and S7 decide the design. Run them first, and stop to re-plan if S1 or S2 fails. S1 must also show that both canaries survive the full disk and the expansion.

## 12. Build sequence and the review loop

| Stage | Work | Done when |
| --- | --- | --- |
| **0. Set up** | Create the repository. Run `labctl skills install --agent claude` there (authoring and playgrounds bundles). Read the `challenge-authoring`, `challenge-format-docs` and general style rules. Settle the name and title, then `labctl content create challenge <name> --dir challenges/<name>`. | The skills are listed by `labctl skills list`, and the content exists (author-private) |
| **1. Spikes** | S1 to S11 on stock playgrounds; destroy each with `labctl playground destroy` | Every row has a measured answer or a chosen fallback |
| **2. Cluster and images** | The agent writes `shop`, `history-gen`, values, the setup service, guard rails, graders, both Dockerfiles, `publish.sh` and its tests. **Hand-off:** the user runs `publish.sh`. The first run also creates the playground (`labctl playground create loki-stopped-working --base flexbox -f playground/iximiuz/manifest.yaml`) and records the registered name in the manifest. The user makes the ghcr package public, and the agent checks it with `DOCKER_CONFIG=<empty dir> docker manifest inspect`. | A fresh `labctl playground start <name>` reaches the broken state with no manual steps, and the hand-run fix in §7 turns it healthy as `oncall` |
| **3. First draft** | `index.md`, `solution.md`, `.solution.sh`, pushed by the agent with `labctl content push`. Debug with the `labs-debug-challenge` skill: start, wait for init, check that no verification task is `completed` before the learner acts, run `.solution.sh`, and wait for all tasks. Also try each blocked path in §4 and confirm the policy denies it. | One clean solve on a fresh attempt |
| **4. Review** | Run `/labs-review-challenge loki-stopped-working` on the pushed draft. It reviews security, learning value, writing and authoring rules. Then it runs a live test as a free-tier learner: init tasks, the initial state, and `.solution.sh` on two fresh attempts. | The report and both live runs are recorded in `docs/review-1.md` |
| **5. Fix and repeat** | Fix every blocker. Content-only fixes: the agent pushes. Image fixes: hand-off, and the user runs `publish.sh` (new tag). Re-run the review. | Verdict: **ready for publication** |
| **6. Optional replay tab** | §8.6, then re-review | Still ready for publication |
| **7. Release** | Set `accessControl` to `anyone`, push, and decide whether to submit to the catalog | A real free-tier session (not only `--as-free-tier-user`) finishes inside its limits |

What the review is likely to flag, designed against from the start:

- **Learning value.** No visible text names the cause. Hints never contain the solving command. Only the outcome is checked, but nobody can reach it without the diagnosis, so the title's promise holds (§5).
- **Description.** The problem comes first, followed by one call to action, in at most two sentences (§6.1).
- **Tasks.** `machine:` on every task. `timeout_seconds` only on the long init. Baselines for every negative condition (`init_scenario_ready`). `hintcheck:` always exits 0. `failcheck:` exits 0 while the attempt can still succeed, and the `run:` that writes its marker exits 1.
- **Pinning.** Every image is pinned by digest and every binary by sha256, so nothing upstream can change under the learner.
- **Completion messages.** One short sentence each, with nothing to learn hidden in them.
- **Style.** Simple International English, hyphens and no em dashes, and no "Why This Matters" section.

## 13. Questions for the user

All answered on 2026-12-10:
- the user runs the image builds;
- two VMs;
- the learner is the namespace-scoped `oncall` user, with guard rails;
- destroying the data fails the attempt;
- passing means Loki works again with all its data and with retention that fits the volume, and nothing grades the order;
- the replay tab comes after the first review, as feedback only;
- no credit;
- the name is `loki-stopped-working`.

Notes to keep in mind:

1. **Retention is graded by projection (added 2026-12-10).** The check is `verify_wont_happen_again`: daily volume × retention period must fit in 80% of the volume, and its hint gives the fill rate. It reads Loki's live config only, to keep it simple, so editing the ConfigMap passes too. The solution explains why the Helm values are the better place.
2. **The title.** "Find Out Why Loki Stopped Working" keeps the imperative that the authoring rules require. The name `loki-stopped-working` drops the verb, which the review may note as a nit.

## References

- Reference challenge: `/home/adam/projects/iximiuz-challenges/graphql-vuln-lab` (`playground/iximiuz/{Dockerfile,manifest.yaml,publish.sh,build-rootfs-image.sh}`, `index.md`)
- Earlier k3s rootfs on the iximiuz base images: `/home/adam/projects/iximiuz-playgrounds/owasp-k3s-cluster`
- labctl skills and rules (source): `/home/adam/projects/labctl/skills/authoring/` (`labs-review-challenge`, `labs-content`, `labs-debug-challenge`, and the rules `challenge-authoring` and `iximiuz-labs`)
- The stock k3s playground manifest: `labctl playground manifest k3s` (dev-machine at 172.16.0.5, cplane-01 at 172.16.0.2)
- [Loki retention](https://grafana.com/docs/loki/latest/operations/storage/retention/), [Loki HTTP API](https://grafana.com/docs/loki/latest/reference/loki-http-api/), [the Loki Helm chart](https://github.com/grafana/loki/tree/main/production/helm/loki)
- [OpenEBS LVM LocalPV](https://github.com/openebs/lvm-localpv), [expanding persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#expanding-persistent-volumes-claims)
- Plans with related lessons: [CREDENTIAL_INCIDENT_LAB_PLAN.md](CREDENTIAL_INCIDENT_LAB_PLAN.md) (`noSSH` as an anti-spoiler, fail-closed evaluation), [GRAPHQL_SECURITY_LAB_PLAN.md](GRAPHQL_SECURITY_LAB_PLAN.md) (custom rootfs challenge)
