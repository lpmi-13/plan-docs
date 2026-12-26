# Run Multi Juicer on iximiuz Labs

Start with the official single-node `k3s-bare` playground and deploy the chart and image from the local checkout. The **MVP is one owner running Multi Juicer on a 2 vCPU / 4 GiB VM**, with a ready Helm deployment, a private HTTPS UI, and working admin sign-in. A disposable team can verify that Juice Shop provisions on demand. After the MVP, [benchmark single-node and multi-node K3s on both tiers](#8-benchmark-single-node-and-multi-node-k3s-on-both-tiers) and use the results to guide the [paid team rollout](#5-expand-to-multiple-teams-on-a-paid-tier) and [LUCID-inspired spectator view](#6-build-a-lucid-inspired-spectator-view).

The plan targets Multi Juicer commit `863e78b9d91461f2db9d1e3eb5d789a215dd34dd`. The checkout's chart and app versions are `8.0.0-local-unreleased`. Build the image from this checkout and set the chart's `repository` and `tag` explicitly so Helm points to that image. The Dockerfile defaults to extracting its challenge catalog from Juice Shop `latest`, so pass the same `v20.5.0` tag that the team pods will use. [Chart metadata](../multi-juicer/helm/multi-juicer/Chart.yaml) · [Dockerfile](../multi-juicer/Dockerfile) · [Release workflow](../multi-juicer/.github/workflows/publish.yml)

## Tier limits and workload budget

| Limit | Basic / free | Paid enhanced playgrounds |
| --- | --- | --- |
| Per VM | 2 vCPU, 4 GiB RAM | 4 vCPU, 10 GiB RAM |
| Per playground | 5 vCPU, 8 GiB RAM total | 10 vCPU, 16 GiB RAM total |
| Sessions | One running playground, 60 minutes total per day | Up to five concurrent playgrounds, up to 24 hours each on the Complete Bundle |
| Disks | Ephemeral | Persistent disks available, advertised up to 100 GB |
| Internet egress | Restricted | Full egress on Tinkerer and enhanced plans |

`labctl` 0.1.126 reported `free` for the authenticated account. Its catalog confirmed that `k3s-bare` is a single VM, with 4 vCPU and 10 GiB requested in the catalog manifest. The platform scales requests to fit the tier. The separate `k3s` entry starts four VMs. Prepare images before starting the free session, and record `labctl playground lifetime "$PLAY_ID"` and the guest's effective CPU, RAM, and disk when it boots. On a paid account, use `labctl playground start --as-free-tier-user` for a free-profile rehearsal. [Pricing](https://labs.iximiuz.com/pricing) · [Tinkerer](https://labs.iximiuz.com/pricing/tinkerer) · [Resource limits](https://labs.iximiuz.com/docs/custom-playgrounds/manifest-reference#resources) · [Stock single-node playground](https://labs.iximiuz.com/playgrounds/k3s-bare)

The chart requests **500m CPU and 512 MiB RAM** with one team and **600m CPU and 768 MiB RAM** with two. Container memory limits total **640 MiB** and **1 GiB**, respectively. Those figures cover one balancer and the listed teams. K3s, CoreDNS, and the guest OS need their own headroom. Keep the default pod resources for the first run, leave LLM and monitoring integrations disabled, and add teams sequentially. [Chart values](../multi-juicer/helm/multi-juicer/values.yaml) · [K3s requirements](https://docs.k3s.io/installation/requirements)

At this revision the admission check rejects a new team when `existing + 1 >= maxInstances`. The MVP sets `maxInstances: 2` to allow one team. Set `3` for the optional sequential two-team trial. [Team admission check](../multi-juicer/internal/routes/public/join.go)

## 1. Prepare the artifacts locally

Create a small staging directory with `values-lab.yaml` and `nodeport.yaml` from the snippets below. Run the build from `/home/adam/projects/multi-juicer` with `LAB_BUNDLE` set to the staging directory's absolute path. The stock K3s rootfs and the inspected custom base image target `linux/amd64`.

```bash
cd /home/adam/projects/multi-juicer
APP_TAG=$(git rev-parse --short=12 HEAD)
APP_IMAGE="lab.invalid/multi-juicer:${APP_TAG}"
JUICE_IMAGE=docker.io/bkimminich/juice-shop:v20.5.0

docker buildx build --platform linux/amd64 --load \
  --build-arg JUICE_SHOP_VERSION=v20.5.0 --tag "$APP_IMAGE" .
docker pull --platform linux/amd64 "$JUICE_IMAGE"
docker save --output "$LAB_BUNDLE/images.tar" "$APP_IMAGE" "$JUICE_IMAGE"

helm lint ./helm/multi-juicer -f "$LAB_BUNDLE/values-lab.yaml"
helm package ./helm/multi-juicer --destination "$LAB_BUNDLE"
```

Use this `values-lab.yaml` for the inspected checkout. Update `tag` if building another revision. The `lab.invalid` reference is a local image tag. K3s resolves it from its node image store after import. At this revision the team deployment leaves the pull policy to Kubernetes, which uses `IfNotPresent` for the explicit version tag. [Team pod template](../multi-juicer/internal/routes/public/join.go) · [Kubernetes image pull defaults](https://kubernetes.io/docs/concepts/containers/images/#default-image-pull-policy)

```yaml
repository: lab.invalid/multi-juicer
tag: "863e78b9d914"
imagePullPolicy: IfNotPresent
replicas: 1
cookie:
  secure: true
ingress:
  enabled: false
service:
  type: ClusterIP
config:
  maxInstances: 2
  juiceShop:
    image: docker.io/bkimminich/juice-shop
    tag: v20.5.0
    imagePullPolicy: IfNotPresent
    llm:
      enabled: false
```

Use this `nodeport.yaml` for the browser entry point. The local chart supports `service.type: NodePort` but has no fixed `nodePort` setting. The additional Service provides a stable `30080` for the playground tab and matches the chart's selectors for the `multi-juicer` release. [Service template](../multi-juicer/helm/multi-juicer/templates/service.yaml) · [Chart selectors](../multi-juicer/helm/multi-juicer/templates/_helpers.tpl)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: multi-juicer-web
  namespace: multi-juicer
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: multi-juicer
    app.kubernetes.io/instance: multi-juicer-multi-juicer
    app.kubernetes.io/part-of: multi-juicer
  ports:
    - name: web
      port: 8080
      targetPort: http
      nodePort: 30080
```

## 2. Run the stock free-tier trial

From the build host, start the stock playground, upload the bundle into the VM, and open SSH. This keeps the checkout image and chart in the session and avoids a guest pull from Docker Hub or GHCR. Stock K3s uses its own containerd store. [K3s image import](https://docs.k3s.io/add-ons/import-images) · [Stock rootfs build](../labs/playgrounds/200.rootfs-ubuntu-k3s-bare/Dockerfile) · [K3s archive setup](../labs/playgrounds/scripts/get-k3s.sh)

```bash
PLAY_ID=$(labctl playground start --quiet k3s-bare)
labctl playground lifetime "$PLAY_ID"
labctl cp -r "$LAB_BUNDLE" "$PLAY_ID:/home/laborant/multi-juicer-lab"
labctl ssh "$PLAY_ID"
```

On the VM, confirm node readiness and import the application images into the `k8s.io` namespace. Check that `k3s ctr` lists both expected tags before installing the chart.

```bash
cd /home/laborant/multi-juicer-lab
kubectl wait --for=condition=Ready node --all --timeout=180s
nproc
free -h
df -h /
sudo k3s ctr -n k8s.io images import images.tar
sudo k3s ctr -n k8s.io images ls -q

helm upgrade --install multi-juicer ./multi-juicer-8.0.0-local-unreleased.tgz \
  -n multi-juicer --create-namespace -f values-lab.yaml --wait --timeout 5m
kubectl apply -f nodeport.yaml
kubectl -n multi-juicer get deployments,pods,services
curl -fsS --retry 15 --retry-delay 2 --retry-all-errors \
  http://k3s-01:30080/multi-juicer/api/readiness
```

From the build host, run `labctl expose port "$PLAY_ID" 30080 --machine k3s-01 --open`. Labs terminates HTTPS and forwards HTTP to the NodePort. Open `/multi-juicer` on the generated HTTPS origin, then use `/` after joining a team. Keep the endpoint owner-only and check that a signed-out browser cannot reach it. The Kubernetes API and the chart's internal and metrics services stay inside the playground. [HTTP port exposure](https://labs.iximiuz.com/docs/playgrounds/expose-http-ports) · [Chart access notes](../multi-juicer/helm/multi-juicer/templates/NOTES.txt)

Retrieve the generated password in the VM terminal and sign in as `admin` using the team join screen. Keep the password out of logs and build artifacts. Helm regenerates the admin password and cookie signing key on upgrades unless supplied explicitly. If a session needs upgrades without invalidating active logins, generate both values at runtime, store them in a mode-`0600` values file on that VM, and reuse that file for upgrades. [Chart secret template](../multi-juicer/helm/multi-juicer/templates/secret.yaml)

```bash
kubectl -n multi-juicer get secret multi-juicer-secret \
  -o jsonpath='{.data.adminPassword}' | base64 --decode
printf '\n'
```

## 3. Check the MVP and optional free-tier headroom

1. For the **MVP**, confirm the ready release, open the owner-only HTTPS UI, and sign in as `admin`. Record time to balancer readiness. If you create `team-one`, confirm its deployment reaches `Ready` and the browser opens its Juice Shop. If a pod reports `ImagePullBackOff`, compare its full image reference with the imported tag. If the web tab fails while the pod is healthy, check the Service's EndpointSlice and the readiness URL on the VM's main interface first.
2. For the **optional two-team trial**, set `maxInstances: 3` on a fresh run, or use the same runtime credentials if upgrading an active release. Use two browser profiles signed into iximiuz Labs, create `team-one` and `team-two` sequentially, and verify each sees its own Juice Shop. Confirm both deployments and both teams in the admin view. A third sequential team should hit the configured cap.
3. Spend 10 minutes navigating both shops and the Multi Juicer UI. Aim for both teams ready within 10 minutes of playground start, at least 500 MiB guest `MemAvailable`, and zero OOM kills, unexpected restarts, or node pressure. Record `free -m`, `vmstat 1 10`, `df -h /`, `sudo k3s crictl stats`, `kubectl describe node`, and `kubectl -n multi-juicer get events --sort-by=.lastTimestamp`. The stock rootfs disables metrics-server, so use those checks for resource measurements.
4. Copy timings and useful diagnostics back with `labctl cp`. Free-session data is disposable. After collecting what you need, destroy the trial with `labctl playground destroy "$PLAY_ID"`.

## 4. Make the run repeatable

Keep the authoring files under `multi-juicer/playground/iximiuz/`. Start with a private `flexbox` manifest using the same named `k3s-bare` rootfs, one `k3s-01` VM, and explicit resources. Open the app in a new window because the chart's content security policy disallows framing. The terminal tab stays available for operations. [Manifest reference](https://labs.iximiuz.com/docs/custom-playgrounds/manifest-reference) · [UI tabs](https://labs.iximiuz.com/docs/custom-playgrounds/ui-tabs) · [Chart values](../multi-juicer/helm/multi-juicer/values.yaml)

```yaml
kind: playground
name: multi-juicer-lab
base: flexbox
title: Multi Juicer Lab
description: A single-node Multi Juicer evaluation lab.
categories: [kubernetes]
playground:
  networks:
    - name: local
      subnet: 172.16.0.0/24
  machines:
    - name: k3s-01
      users:
        - name: root
        - name: laborant
          default: true
      drives:
        - source: k3s-bare
          mount: /
          size: 30GiB
      network:
        interfaces:
          - network: local
      resources:
        cpuCount: 2
        ramSize: 4GiB
  tabs:
    - kind: terminal
      name: Terminal
      machine: k3s-01
    - kind: http-port
      name: Multi Juicer
      machine: k3s-01
      number: 30080
      target: window
  accessControl:
    canList: [owner]
    canRead: [owner]
    canStart: [owner]
```

Create the definition with `LAB_NAME=$(labctl playground create multi-juicer-lab --base flexbox --file playground/iximiuz/manifest.yaml --quiet)`. Keep the slug returned by the CLI for subsequent `labctl playground manifest "$LAB_NAME"`, `labctl playground update "$LAB_NAME" --file playground/iximiuz/manifest.yaml`, and `labctl playground start "$LAB_NAME"` calls. Check the saved manifest for the ACL, VM size, and tab before starting. The tab serves the app after the bundle is uploaded and installed. If the account is at its custom-definition quota, use the stock trial flow. [Create and update a custom playground](https://labs.iximiuz.com/docs/custom-playgrounds/first-custom-playground)

To bake a rootfs for repeated use:

1. Start a dedicated rootfs Dockerfile from `ghcr.io/iximiuz/labs/rootfs@sha256:113a84bc79e81bf6ccb08760ad1996fd091834c7f86283a1bae5e4f851fcb2d6`, the inspected `linux/amd64` manifest for `ubuntu-k3s-bare-0f076c61`. It supplies the minimal K3s service, Kubernetes tools, and bootable Linux userland. Keep the build context to the intended files and build for `linux/amd64`. [Official image recipe](../labs/playgrounds/200.rootfs-ubuntu-k3s-bare/Dockerfile) · [Custom rootfs requirements](https://labs.iximiuz.com/docs/custom-playgrounds/custom-rootfs)
2. Publish only materials approved for anonymous download to a versioned GHCR package, verify the pushed image from an anonymous Docker configuration, and replace `drives[0].source` with `oci://ghcr.io/<namespace>/<rootfs>@sha256:<digest>`. Use the authenticated `labctl cp` path for checkout artifacts that should stay private. The sibling Victoria Guide demonstrates building, verifying anonymous pull, and pinning the rootfs digest. [Victoria Guide Dockerfile](../victoria-guide/iximiuz/Dockerfile) · [Publish script](../victoria-guide/iximiuz/publish-rootfs-image.sh)
3. If the lab artifacts are approved for the public rootfs, copy the packaged chart, lab values, NodePort YAML, and app image archive under `/opt/multi-juicer-lab/`. Leave Kubernetes state, kubeconfigs, and credentials out of the image. Run a bounded, idempotent init task as `root` with `KUBECONFIG=/etc/rancher/k3s/k3s.yaml`. Wait for the node, import the archives into K3s, install the release if absent, apply the NodePort, and verify reachability. Keep image import and app setup logs visible in `labctl playground tasks`. [Argo Remote Lab K3s import](../argo-remotelab/playground/iximiuz/image/bootstrap-gitops-lab.sh) · [GitLab fixed NodePort](../gitlab-k8s/playground/iximiuz/gitlab-web.yaml) · [Init task behavior](https://labs.iximiuz.com/docs/custom-playgrounds/init-tasks)
4. Start a fresh run at free-tier limits and repeat the browser and resource checks. Record the successful manifest, boot time, image references, and Git commit. Keep the previous rootfs digest and manifest revision so you can update the definition back and start a fresh run if a new image fails.

## 5. Expand to multiple teams on a paid tier

Use the same image bundle on one **4 vCPU / 10 GiB** `k3s-bare` VM for the first paid rehearsal. Start with four teams, then test eight only if four stay responsive. On this revision, use `maxInstances: 5` and `9` for those sequential targets. The current admission check lists deployments before creating one, so test a simultaneous join burst before relying on the cap for an event. Keep one balancer initially. If the balancer saturates, measure a second replica with a fixed runtime cookie signing key. To rehearse balancer failover, put the replicas on different nodes within the paid playground's total resource budget and test a worker restart. [Team admission check](../multi-juicer/internal/routes/public/join.go) · [Multi Juicer architecture](../multi-juicer/ARCHITECTURE.md) · [Resource limits](https://labs.iximiuz.com/docs/custom-playgrounds/manifest-reference#resources)

| Rehearsal | Workload CPU requests | Workload RAM requests | Workload RAM limits |
| --- | ---: | ---: | ---: |
| Four teams and one balancer | 800m | 1.25 GiB | 1.75 GiB |
| Eight teams and one balancer | 1,200m | 2.25 GiB | 3.25 GiB |

These are chart totals. Measure real usage during a join burst and a sustained period of normal browser traffic. Record team readiness time, page response times, pod restarts, guest memory, CPU, and storage. Pick the event cap from the highest passing rehearsal with headroom for late joins and the display. Budget separately for the OS, K3s, and any collector. Reserve time for setup and teardown inside the paid session lifetime. [Chart resource defaults](../multi-juicer/helm/multi-juicer/values.yaml) · [Paid session limits](https://labs.iximiuz.com/pricing)

For an event across multiple sittings, enable persistence on the active run with `labctl playground persist "$PLAY_ID"` and test `stop` followed by `restart` during rehearsal. Verify teams, scores, and locally imported images survive. Export score and replay data separately because a new play starts from its template, and the internal registry is emptied even across a stop/restart. [Persistent playgrounds](https://labs.iximiuz.com/docs/playgrounds/persistent-playgrounds) · [Registry lifetime](https://labs.iximiuz.com/docs/playgrounds/container-registry#lifetime-and-persistence)

For shared participation, plan one authenticated browser entrance for the invited roster and keep the operator's shell, Kubernetes API, private webhook, and metrics internal. Labs' private exposed ports are owner-only. Definition ACLs and training enrollment govern who can launch a run. For a shared live round, validate the participant path behind an authenticated gateway with an invited account and a signed-out browser. Spectators should reach a read-only display separately. [HTTP port access](https://labs.iximiuz.com/docs/playgrounds/expose-http-ports) · [Training access control](https://labs.iximiuz.com/docs/instructor-led-training/training-access-control)

## 6. Build a LUCID-inspired spectator view

LUCID pairs a scoreboard and overview with team and event drill-downs. Its producers select highlights for a shared display, while remote viewers can choose how much detail they see. Translate that structure to Multi Juicer's data model, where each team has its own Juice Shop and the app records solves, score changes, and instance readiness. [Turner et al., *LUCID: A Visualization and Broadcast System for Cyber Defense Competitions*, pp. 72–75](</home/adam/Downloads/LUCID visualization.pdf>)

| LUCID idea | Multi Juicer spectator experience |
| --- | --- |
| Competition summary | A ranked team grid with score deltas, challenge counts, and a live highlights rail for a projector. Give instance readiness its own text label so spectators can see when a team is waiting for its shop. Use the existing Score Overview and CTF View as the baseline. |
| Team drill-down | Show progress by challenge group, a score history, and instance availability. Use a plain-language overview with an optional technical detail panel. |
| Chronological event drill-down | Provide a team-filterable timeline of joins and solves. Explain each score change using the challenge category, difficulty, and points. Mark first solves and show the underlying timestamps in detail view. |
| Producer-selected highlights and commentary | Let a host pin a highlight and add a short text caption. Add replay at event time with pause, scrub, and jump to live, so late viewers can catch up. Offer an independent viewer mode with optional technical detail. Consider consented video or live commentary after validating the display. |

Start with the existing read surfaces through a small collector on the same VM or a browser prototype on the operator's laptop. Use `/multi-juicer/api/score-board/top` for ranks, `/multi-juicer/api/activity-feed` for joins and solves, `/multi-juicer/api/challenges` for metadata, and `/multi-juicer/api/teams/{team}/status` for known-team readiness and solved history. Fetch upstream once per run, cache the latest snapshots, and fan out from the collector as spectator numbers grow. The inspected code caps the activity feed at 30 entries and the leaderboard at 24 teams. [Scoreboard handler](../multi-juicer/internal/routes/public/score-board.go) · [Activity handler](../multi-juicer/internal/routes/public/activityFeed.go) · [Team status](../multi-juicer/internal/routes/public/teamStatus.go) · [Challenge catalog](../multi-juicer/internal/routes/public/challenges.go)

Build the display against a synthetic fixture first. For live replay, persist an append-only stream with schema version, event ID, competition and run IDs, team display ID, event time, collection time, and the allowlisted fields needed for each event. An embedded store such as SQLite can serve one collector and export a JSON Lines replay at the end of a session. Deduplicate retries and reconcile against team snapshots after reconnecting. Show when a source is stale and mark gaps if a disconnect outlasts the feed window. For complete event archives or larger cohorts, add a server-side exporter from persisted scoring state with stable event IDs and a full snapshot or cursor. Keep the display and its relay limited to sanitized scoring, readiness, and host notes. [Scoring implementation](../multi-juicer/internal/scoring/scoring.go)

## 7. Choose where the visualization runs

| Topology | When to use it | Capacity and operations |
| --- | --- | --- |
| **One VM, one playground** | MVP, fixture replay, and the first lightweight live dashboard. | Try the display in the browser with one free-tier VM. On paid, start with the same 4 vCPU / 10 GiB VM for the competition and a small collector. Upgrade for measured resource pressure, session duration, or persistence. |
| **Two VMs, one playground** | Put the display and event store on their own VM while keeping one playground to operate. | For a paid rehearsal, request 4 vCPU / 10 GiB for K3s and 2 vCPU / 4 GiB for the display. The 6 vCPU / 14 GiB total fits one paid playground. Use the same playground network for the filtered feed and assign resources to match measured load. A free playground can also host two small VMs within its aggregate cap, subject to its playtime and egress limits. |
| **Two concurrent paid playgrounds** | Give replay, broadcast, or a separate spectator audience its own lifecycle and resource budget. | Use an independent competition play and display play. Each has its own network and image store. Use two of the advertised five paid slots. Keep the competition working when the display restarts or consumes CPU. |
| **Multiple competition playgrounds plus one display** | Add isolated cohorts when one cluster no longer fits or independent rounds are useful. | Two cohort plays and one display use three slots. Keep one Multi Juicer cluster per cohort so teams share their cohort's score state. Start with per-cohort boards. If a combined score is needed, define event windows, scoring version, global team IDs, tie handling, and first-solve rules before merging feeds. |

The paid limits permit multiple concurrent playgrounds on one account. Multiple VMs in a single playground count as one running session. Verify the limits on the account before booking a rehearsal and check the effective machine allocations at start. [Pricing](https://labs.iximiuz.com/pricing) · [Multi-machine playgrounds](https://labs.iximiuz.com/docs/custom-playgrounds/multi-machine-playgrounds) · [Per-run registry](https://labs.iximiuz.com/docs/playgrounds/container-registry)

For the first two-playground rehearsal, run both `labctl port-forward -L` sessions from the operator's workstation. Bind them to loopback. Forward the competition's filtered read feed to one local port and the display's authenticated ingestion endpoint to another. A small workstation relay reads from the first and pushes events to the second with retries. This gives the two isolated networks a controlled data path. For unattended operation, move that relay to an approved host reachable by outbound HTTPS from both plays and issue scoped credentials per competition source. The display can reconnect and replay from its last stored event. [Local port forwarding](https://labs.iximiuz.com/docs/playgrounds/forward-local-ports)

Keep the first visualization rehearsal small. Have a new viewer identify the leader, explain a score change, and drill into the team or event that caused it. Check that scores match the source, updates reach the display within five seconds of appearing in the Multi Juicer API during normal operation, and replay yields the same final scores after a display restart. Disconnect the relay during the two-play rehearsal to confirm that teams can keep playing and the display shows staleness before it recovers.

## 8. Benchmark single-node and multi-node K3s on both tiers

Measure two differences. Compare the single-VM and two-VM configurations to see what each tier can run. Within each two-VM cluster, keep the balancer on the server and move the Juice Shop workloads between the server and agent. This keeps the cluster's CPU and memory allocation fixed while testing the additional network hop. Record the effect of moving application CPU and memory pressure to the worker alongside the network-only measurements.

| Run | K3s server | K3s agent | Comparison |
| --- | --- | --- | --- |
| Free, one node | 2 vCPU / 4 GiB | None | Free single-node baseline |
| Free, two nodes | 2 vCPU / 4 GiB | 2 vCPU / 4 GiB | Co-located and split placement within one free playground, 4 vCPU / 8 GiB total |
| Paid, one node | 4 vCPU / 10 GiB | None | Paid single-node baseline |
| Paid, two nodes | 2 vCPU / 5 GiB | 2 vCPU / 5 GiB | Co-located and split placement with the same 4 vCPU / 10 GiB aggregate as paid single-node |
| Paid, two larger nodes | 4 vCPU / 8 GiB | 4 vCPU / 8 GiB | Optional capacity run after the paired tests, 8 vCPU / 16 GiB total |

The free comparison adds one VM because the K3s server's minimum of two CPU cores already uses the single-VM CPU allotment. Use the free within-cluster placement comparison for the network question and record the one-VM versus two-VM result as a practical topology comparison. Check actual guest and node allocations before running. [iximiuz per-VM and per-playground limits](https://labs.iximiuz.com/docs/custom-playgrounds/manifest-reference#resources) · [K3s server and agent minimums](https://docs.k3s.io/installation/requirements#hardware)

### Keep the comparisons repeatable

1. Use a `flexbox` benchmark manifest with one schedulable `k3s server` and, for two-node runs, one `k3s agent` on the same playground network. Give the nodes stable names and use that network for node registration and Flannel traffic. Boot the same pinned OS rootfs and K3s release in both shapes, with the same bundled components, SQLite datastore on the server, and Flannel VXLAN settings. Preload K3s system images, app images, and the measurement tools on each relevant node. Keep the base catalog `k3s` configuration as a reference. It requests four VMs, including a development VM. [Multi-machine playgrounds](https://labs.iximiuz.com/docs/custom-playgrounds/multi-machine-playgrounds) · [K3s architecture](https://docs.k3s.io/architecture) · [Flannel options](https://docs.k3s.io/networking/basic-network-options)
2. Label the nodes by role, pin the balancer to the server with the chart's `nodeSelector`, and set `config.juiceShop.affinity` to require the selected node before creating benchmark teams. Recreate the teams from the same fixture between placement runs so the new placement applies. Verify pod and node IPs with `kubectl get pods -n multi-juicer -o wide` and record the Juice Shop Service's EndpointSlice. Requests must reach a ready team pod on the intended node. Keep the number of balancer replicas at one for these comparisons. [Balancer template](../multi-juicer/helm/multi-juicer/templates/deployment.yaml) · [Team pod placement](../multi-juicer/internal/routes/public/join.go) · [Kubernetes node selection](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
3. Use the same chart and image references, browser or test client, Labs region, fixture, and request mix. Label actual free-account runs and paid-account `--as-free-tier-user` runs so the results show which environment was tested. Start with two teams in every configuration. If a configuration cannot sustain two, record that result and add a one-team run to every configuration for the common comparison. Split free testing over multiple days if needed to stay within the 60-minute daily budget. Alternate co-located and split placement order across starts. Aim for three repetitions per case across fresh runs and record any incomplete sample sets.

### Measure the app, network, and recovery

| Measurement | Procedure and numbers to record |
| --- | --- |
| Startup and team provisioning | Record seconds from playground start to cluster readiness, from Helm start to balancer readiness, and from each accepted join to the first successful team page. Record whether each run started with images imported. Keep cold image import time as its own measurement. |
| Application latency and throughput | From the same workstation, run k6 over an authenticated `labctl port-forward` bound to loopback and targeting the server's NodePort in every run. Use `cookie.secure: false` in the disposable benchmark release for HTTP through this private tunnel. Create team sessions during setup and send the correct session cookie on each team request. Use a fixed mix of scoreboard reads and ordinary Juice Shop page reads, and record each route separately. Try 5, 15, and 30 total requests per second with a 60-second warm-up and a 120-second sample per rate. Report p50, p95, and p99 in milliseconds with request counts, successful requests per second, error percentage, and dropped iterations. Check response content so a redirect to the join page counts as a failed team request. Time the normal private HTTPS browser path separately using the standard secure-cookie profile. [k6 constant arrival rate](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/) · [Local port forwarding](https://labs.iximiuz.com/docs/playgrounds/forward-local-ports) |
| Cross-node network path | Run a small probe pod on the server against identical short HTTP echo responses from a pod on the server and a pod on the agent. Use direct pod IPs first, followed by a Service with one endpoint for each path. Record median and p95 response times and failures. On the two-VM runs, measure VM-to-VM RTT and packet loss with `ping`, then run short `iperf3` tests between private VM addresses in both directions and save achieved Mbit/s and TCP retransmits. Run throughput probes outside the app load window. Record the CNI backend, interface MTU, and pod placement. The VM-to-VM figures do not apply to single-VM runs. [Flannel networking](https://docs.k3s.io/networking/basic-network-options) · [iperf3 options](https://software.es.net/iperf/invoking.html) |
| Resource pressure and sustained operation | Sample CPU, available memory, and disk on each node with `vmstat`, `free`, `df`, and `k3s crictl stats`. Use the container cgroup's `cpu.stat` counters for throttling. Track OOMs, restarts, node pressure, and API readiness. Run 10 minutes at one passing common rate on all configurations. Report the highest tested rate at p95 ≤ 500 ms on both routes, under 1% failed requests, and zero dropped iterations as a provisional comparison threshold. Record where the load generator or tunnel hits its own limit. [Linux cgroup v2 CPU counters](https://docs.kernel.org/admin-guide/cgroup-v2.html#cpu-interface-files) |
| Failure isolation and recovery | In each configuration, restart one disposable Juice Shop pod while probing the affected team, a second team, and the scoreboard every second. Then use `labctl playground machine reboot` on the only VM in the single-node case and on the agent in the two-node case. For the worker reboot, place the affected team on the agent and the second team with the balancer on the server. Record seconds from fault to three consecutive successful probes, failed probes per endpoint, time to node and pod `Ready`, and whether a known fixture score is restored. Track any workstation tunnel reconnect time separately. A server reboot is an additional two-node control run for the shared control plane and datastore. [Machine operations](https://labs.iximiuz.com/docs/debugging-playgrounds/labctl-playground-machine) · [K3s single-server architecture](https://docs.k3s.io/architecture#single-server-setup-with-an-embedded-db) |

To test traffic isolation as well as fault isolation, run an allow/deny smoke check with the same labelled test clients and HTTP echo pods in a disposable namespace. Apply a NetworkPolicy that allows only the intended client to reach the test service. Check the allowed and denied flows with source and destination co-located, then on different VMs. Record expected versus actual reachability for each pair. Report those results alongside the placement tests, which use the normal cluster networking configuration. [K3s network policy controller](https://docs.k3s.io/networking/networking-services#network-policy-controller) · [Kubernetes NetworkPolicies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

### Publish the measured results

Save a CSV or JSON report and raw k6, network probe, and Kubernetes outputs outside the playground. Tag each result with the run ID, tier and test mode, region, requested and effective VM sizing, versions, node placement, rate, repetition, and timestamp. Record each run separately and summarize median and range across repetitions. For each tier report the two-VM minus single-VM latency, throughput, and recovery deltas, and the paired cross-node minus same-node latency in milliseconds and percent. Include the number of failed probes on the unaffected team during a worker reboot. This is the number that shows how much of the app stayed available while one node was down.

| Result to fill after rehearsal | Free single | Free two-node, co-located / split | Paid single | Paid two-node, co-located / split |
| --- | --- | --- | --- | --- |
| Scoreboard and team-page p95 at the same offered rate, ms | Pending | Pending | Pending | Pending |
| Successful requests/s and failed request % at that rate | Pending | Pending | Pending | Pending |
| Highest tested passing request rate, requests/s | Pending | Pending | Pending | Pending |
| Same-node and cross-node echo p95, ms | Pending, same-node only | Pending | Pending, same-node only | Pending |
| VM-to-VM RTT and throughput, ms and Mbit/s | — | Pending | — | Pending |
| Team provisioning and recovery, seconds | Pending | Pending | Pending | Pending |
| Node reboot recovery and failed probes by endpoint | Pending | Pending | Pending | Pending |

The local checks covered the chart, catalog manifests, CLI flags, and registry metadata for the K3s base, Juice Shop, and the Go and Node build images. The live MVP, benchmark measurements, and visualization topologies still need rehearsal.
