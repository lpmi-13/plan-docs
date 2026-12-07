# Azure Remote Networking Lab on iximiuz Labs

## Decision

Build and test an **Azure networking lab on iximiuz Labs first**. Use Floci AZ for Azure-shaped resource state, Linux VMs and networking for real packet behavior, and PathViz to show what packets actually do. Publish a scripted, disposable lab and gauge learner interest before investing in Azure DevOps emulation.

**Azure DevOps is a separate initiative.** The networking lab must start, teach its lessons, and reset without an Azure DevOps service or changes to Floci AZ. If the lab earns further investment, a small PR that adds a basic Azure DevOps CRUD API slice to Floci AZ could be a useful first step in the DevOps initiative. A functioning Pipelines emulator would be a much larger follow-on effort.

The remote iximiuz environment is the primary target. A local version is a stretch goal. The design may use multiple playgrounds connected by an overlay network; it is not constrained to one playground's resources.

## Phase 0 MVP: Floci UI and a 3-tier app (implemented)

The first deliverable is narrower than the networking MVP below. It is one remote Labs playground in which a learner can see the Azure resources in Floci UI and confirm that a basic 3-tier web app works on real VMs. There are no exercises, no enforcement, and no PathViz yet. It lives in `azure-remote-lab/` (see its README).

| Machine | ARM resources in Floci (`rg-azlab`) | Address | Runs |
| --- | --- | --- | --- |
| `mgmt` | none: lab control plane | 10.10.0.10 | Floci AZ 0.17.0 and Floci UI 0.9.0 in Docker, lab console |
| `web` | `vm-web`, `nic-web`, `pip-web` in `snet-web` + `nsg-web` | 10.10.1.4 | TypeScript web server on Node.js 24 (type stripping, no build step) |
| `app` | `vm-app`, `nic-app` in `snet-app` + `nsg-app` | 10.10.2.4 | FastAPI app server (FastAPI rather than Django: the tier is a small JSON API) |
| `db` | `vm-db`, `nic-db` in `snet-data` + `nsg-data` | 10.10.3.4 | PostgreSQL 16 |

Decisions:

- **Languages:** TypeScript for the web tier, Python for the app tier and the lab tooling, PostgreSQL for the database.
- **One Labs network, 10.10.0.0/16, equal to the VNet's address space.** Each machine's real address is its NIC's static private IP in ARM, so the mapping is exact. The cost is that the subnets share one L2 network, which the lab console labels. Separate Labs networks and a router come with the networking MVP.
- **One source of truth.** `lab/topology.json` drives the manifest's machine addresses, the ARM seed, the systemd units, and the checks.
- **Self-contained manifest.** A renderer inlines every source as a startup file (13 of the 20 allowed), so a playground needs no image build or content push.
- **Floci UI behind the Labs proxy.** Floci starts Floci UI on the first request to `/_floci/ui` and then redirects to port 4500, a redirect the Labs proxy cannot follow. An init task makes that first request, and a tab opens port 4500 directly.
- **The lab console separates the evidence.** It shows Azure intent (ARM state from Floci), the lab mapping (each tier reports its address, which must equal its NIC's ARM IP), and observed behaviour (a real request through web → app → db). It labels what is not real: NSG rules are stored but not enforced, the public IP is synthesized, and the VMs in Floci are mocked records.

Verified on 2026-11-30: a fresh playground started from the manifest passed all 21 checks with no manual repair. Every init task had finished about 15 seconds after boot. Memory use was about 430 MiB on `mgmt` (3 GiB) and about 240 MiB on each tier (1 GiB). The playground uses 5 vCPU and 6 GiB in total, within the free tier's per-playground limit. Two Labs details came up: the Ubuntu image has no `xz`, and a failing init task is retried continuously, so init scripts must clean up after themselves.

## What the existing projects provide

| Component | Useful capability | Boundary for this lab |
| --- | --- | --- |
| [Floci AZ](../floci-az/README.md) | ARM-compatible state for virtual networks, subnets, NICs, public IPs, NSGs, VMs, private DNS, and other services; Azure CLI and Terraform/OpenTofu workflows; an on-demand [Floci UI](../floci-az/docs/ui/index.md). | Its [Network implementation](../floci-az/docs/services/network.md) stores ARM state. It does not create L2/L3 networks, allocate real IPs, route packets, enforce NSGs, or implement real private endpoints, load balancing, and gateways. VM container mode creates containers but does not make Azure VNet and NSG state into real network isolation. |
| [PathViz](../pathviz/README.md) | Live browser view of packet travel through Linux device, bridge, and IP Netfilter hooks, including forwarding, NAT, and the stage where a packet stops. It can observe a host or a selected network namespace. | It observes traffic; it does not enforce policy or calculate Azure routes. Its probes can show a stopped stage but do not, by themselves, identify the exact NSG or nftables rule responsible. It is designed for focused, low-volume learning traffic. |
| [iximiuz Labs FlexBox](https://labs.iximiuz.com/docs/custom-playgrounds/manifest-reference) | Scripted Linux VMs, isolated subnets, multi-interface routers, startup files, init tasks, browser tabs, and per-VM root access. | Resources and concurrent playground counts depend on the Labs plan. Playgrounds have isolated native networks; an overlay can connect separate playgrounds when needed. |

The central distinction is **three kinds of evidence**:

1. **Azure intent:** what Floci AZ says exists in ARM state: VNet, subnets, NICs, NSG associations and rules.
2. **Linux implementation:** what the lab's topology and reconciliation script configured: interfaces, routes, forwarding, conntrack, and nftables rules.
3. **Observed behavior:** what PathViz and a traffic probe actually saw: forwarding, translation, delivery, drop, or missing route.

The UI should present these separately. A calculated Azure-style path is a prediction; a successful request or PathViz trail is evidence about the Linux lab. Neither proves parity with Azure's real data plane.

## Learner experience and visualization

A junior engineer should be able to select a source VM, destination VM, protocol, and port, then answer:

- Which ARM resources appear to govern this connection?
- Which subnet and NIC associations and NSG rules should apply?
- What route and Linux rule did the lab derive from that state?
- Did a real packet follow the expected route, and where did it stop or change address?
- How did the outcome change after editing a route or NSG rule?

The first version can combine existing views with a small lab-specific page:

| View | What it should show |
| --- | --- |
| Resource view | Floci UI for the Azure-shaped resource inventory and supported operations. Do not present it as a complete Azure Portal clone. |
| Topology view | Mapped ARM VNet/subnet/NIC/NSG resources alongside the actual Labs VMs, interfaces, and subnet addresses. Mark any synthesized or unmapped ARM addresses. |
| Expected path | A step-by-step prediction from the subset of Azure rules implemented by the lab, with the matching rule and priority where known. Label unsupported Azure behavior explicitly. |
| Enforced path | The generated nftables rules, counters, routes, and the ARM resource/rule ID from which each was derived. |
| Packet view | PathViz on the relevant router or endpoint namespace, filtered to the exercise flow, plus the traffic test result. |
| Change comparison | Before/after snapshots of ARM state, Linux rules, and observed reachability after a learner changes a rule. |

For a drop, show the reconciler's rule mapping and nftables counters or targeted tracing alongside PathViz. PathViz can locate the Netfilter stage; it should not be made to claim an exact rule match it did not observe.

## First remote lab: bounded networking MVP

Use a reproducible FlexBox manifest with a management VM running Floci AZ and its UI, a client VM, an application VM, and a dual-homed Linux router/firewall. Place client and application on separate Labs networks. Seed matching ARM resources in Floci AZ, then keep an explicit mapping from ARM resource IDs to the already-provisioned Labs VMs and interfaces. Labs creates the actual VMs; a Floci VM record or container is not automatically the same machine.

```mermaid
flowchart LR
    CLI[Azure CLI or Terraform] --> ARM[Floci AZ ARM state]
    ARM --> UI[Floci UI and lab topology view]
    ARM --> Mapper[Lab reconciler]
    Mapper --> Linux[Routes and nftables on Labs VMs]
    Client[Client VM] --> Router[Router/firewall VM] --> Server[Application VM]
    Linux --> Router
    Router --> Viz[PathViz and traffic probes]
    ARM --> Compare[Expected versus observed view]
    Viz --> Compare
```

The first reconciler should have a deliberately small, documented contract: map named subnet CIDRs and interfaces; apply a defined subset of subnet-level NSG ingress and egress rules with priority, protocol, source/destination CIDR, and ports; maintain connection tracking for replies; and report unsupported fields rather than silently treating them as enforced. Give it a dedicated nftables table so it can replace only its own rules. Start with IPv4 TCP and ICMP scenarios; add NIC-level NSGs, service tags, application security groups, peering, private endpoints, load balancers, and more exact Azure semantics only when exercises require them.

Use two or three short exercises:

1. **Allowed flow:** create a VNet, two subnets, and a rule allowing the client to reach the application. See the predicted path, successful request, and PathViz's forwarded packet.
2. **Denied flow:** change the rule or port, reconcile, and compare the blocked request with the rule and PathViz stage. A learner should be able to distinguish policy from an application that is not listening.
3. **Routing failure:** break the route or forwarding path while leaving policy permissive. Show why a missing route produces a different diagnosis from an NSG deny.

These exercises make the difference between *resource state*, *enforcement*, and *packet evidence* concrete. They do not require Azure DevOps.

### Scripted deployment

- Keep the FlexBox manifest, startup files, seed ARM resources, reconciler, traffic generators, and reset script together in version control. Pin images and tool versions where practical.
- Use Labs init tasks to install and start Floci AZ, configure the VMs and router, seed the ARM state, apply the first policy, and run preflight checks. The [manifest reference](https://labs.iximiuz.com/docs/custom-playgrounds/manifest-reference) supports ordered init tasks and startup files.
- Verify the selected Labs kernel has nftables, the NFLOG module, and the hooks PathViz needs. PathViz [documents its prerequisites](../pathviz/README.md#usage), including root access and `nfnetlink_log`.
- Expose only the required browser views. Labs [HTTP port exposure](https://labs.iximiuz.com/docs/playgrounds/expose-http-ports) is private by default; PathViz also has its own access token. Keep service endpoints and traffic-capture permissions appropriate for a disposable teaching environment.
- Make reset deterministic: restore the seed ARM state, regenerate the lab's nftables table, clear test traffic and captures, and recheck the three exercise outcomes.

### Multiple playgrounds and local execution

A single playground is a convenient first packaging choice because the packet path stays within its native subnets and is easier to inspect. It is **not a feasibility limit**. If CPU, memory, isolation, or teaching needs call for it, move Floci/UI, workload networks, or observability into separate playgrounds and connect them over the available overlay, such as Tailscale. Script overlay identity, addressing, DNS, startup ordering, and teardown as part of the ephemeral environment. Keep track of which packets traverse the overlay so the topology view does not mistake overlay transport for an Azure VNet hop.

The local stretch goal can use Linux network namespaces, bridges, and veth pairs, or multiple Docker networks, with the same ARM-to-rule reconciler. Running everything on one ordinary Docker network can demonstrate Floci's control plane but cannot demonstrate subnet isolation until the Linux topology and rules are added.

## Release gate and interest check

Before publishing, launch a fresh playground from the script with no manual repair and verify:

| Gate | Evidence |
| --- | --- |
| Provisioning | Floci, Floci UI, the topology, reconciler, PathViz, and application are reachable and the ARM inventory matches the machine mapping. |
| Enforcement | The allowed, denied, and routing-failure exercises each produce the intended real network result; repeated reconciliation leaves the same rules. |
| Explanation | The expected-path view names the state it used; the observed view shows a real probe and PathViz trail; unsupported Azure behavior is visible rather than implied. |
| Reset | A learner can repeat the exercises from a clean state without recreating the playground. |
| Resources | Measure startup time and memory/CPU use on the intended Labs plan; split services across playgrounds if needed. |

Publish the working networking lab first, then assess starts, exercise completion, observed confusion, and direct feedback from junior engineers. Use that evidence to choose the next Azure networking scenarios and whether Azure DevOps is worth a separate investment. Do not make DevOps functionality a release gate for this lab.

## Separate Azure DevOps initiative

Azure DevOps is its own organization/project service, with APIs at `dev.azure.com/{organization}/_apis/...`; it is [not an ARM provider](https://learn.microsoft.com/en-us/azure/devops/integrate/how-to/call-rest-api?view=azure-devops). Floci AZ's [service routing](../floci-az/src/main/java/io/floci/az/core/AzureRoutingFilter.java) could be extended, so a scoped implementation is technically possible, but the current network and sidecar support does not supply an Azure DevOps server.

**Possible first PR after deciding to pursue DevOps:** add a narrow, versioned Azure DevOps REST endpoint for organization-scoped project list/get/create/delete, with persistent emulator state and minimal test authentication. Add repository metadata CRUD only if a concrete client or exercise needs it. Route it as a distinct DevOps service; do not invent ARM resources for it. The [Azure DevOps Terraform provider](https://registry.terraform.io/providers/Microsoft/azuredevops/latest/docs) accepts a configurable organization URL and could provide an early client compatibility test. The Azure DevOps CLI is a weaker first target because Microsoft [documents it as cloud-only](https://learn.microsoft.com/en-us/azure/devops/cli/?view=azure-devops). This PR would establish an API slice, not Pipelines, Repos Git transport, or an Azure DevOps UI.

If learner demand justifies a Pipelines emulator, treat it as a separate distributed system: Git server and webhooks; YAML template/trigger processing; pipeline controller and queue; agent registration and job delivery; task packages; scoped credentials; logs, timeline, cancellation, and artifacts; and a UI for runs. Independent Linux runners can live in other playgrounds over the overlay. Microsoft's [open-source Pipelines agent and protocol design](https://github.com/microsoft/azure-pipelines-agent/blob/master/docs/design/auth.md) make an authentic agent integration technically possible, but implementing its server side is substantial work. [runner.server](https://github.com/ChristopherHX/runner.server) is a useful alternative foundation for a faster prototype; its Azure Pipelines support is explicitly experimental and covers a subset, and it uses a modified GitHub Actions runner rather than proving compatibility with Microsoft's agent. A Git service such as Gitea can provide real repository behavior, but its UI and native CI are not Azure DevOps.

Real Azure DevOps Services plus a Linux agent inside Labs is the high-fidelity comparison if an external cloud control plane is acceptable. Azure DevOps Server is a poor Labs-native route because it [requires Windows and SQL Server](https://learn.microsoft.com/en-us/azure/devops/server/requirements?view=azure-devops-server). A fully functioning **bounded teaching emulator** is achievable across playgrounds; reproducing the entire Azure DevOps product and portal is a different, much larger goal.

## Sequence

0. **Phase 0 MVP (done):** Floci AZ and Floci UI with seeded ARM state, an explicit machine mapping, a 3-tier app (TypeScript, FastAPI, PostgreSQL) on real VMs, and a lab console with checks. See [Phase 0 MVP](#phase-0-mvp-floci-ui-and-a-3-tier-app-implemented).
1. **Prove the Labs networking substrate:** kernel/PathViz preflight, two subnets, routing, one enforced allow/deny rule, and a real probe.
2. **Build the Azure lab:** Floci ARM seed and UI, explicit machine mapping, reconciler, expected/observed visualization, exercises, reset, and fresh-start validation.
3. **Publish and learn:** measure use and collect feedback before expanding the networking lab or starting DevOps work.
4. **If warranted, start the DevOps initiative:** consider the small project CRUD API PR to Floci AZ as its first compatibility spike.
5. **Only then evaluate Pipelines:** test either official-agent registration against an emulator backend or a runner.server-based prototype with representative Azure YAML, Git events, logs, artifacts, and deployment into the established lab.

This sequence preserves a useful Azure cloud networking lab even if the DevOps initiative never starts.
