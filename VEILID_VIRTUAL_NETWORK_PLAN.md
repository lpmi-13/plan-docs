# Veilid Virtual Network on an iximiuz Playground: plan

**Status (2026-12-12).** The scope is settled, and so are the follow-up questions (§9): the repository, run-time keys, and packets before the dashboard. "No network key" was settled first, then replaced by an ephemeral key once S15 met the user's condition. Spike S12 then showed that every key can be made at run time. S13 measured that no node, no ceremony run, and no hand-run `veilid-server` can reach the Internet under either of two isolation layers (§3, §4.6). The user then asked for two more checks before finalizing, also run the same day:
- **S14:** the network runs within free-tier limits, at 1 vCPU and 512 MiB per VM.
- **S15:** an ephemeral network key, made at boot and never in the image, works as a third isolation layer, and the packet view still names every node.

**S16** fixed an IPv6 addressing flaw that S15 exposed. The rest of the design is proposed. Nothing is built, and the repository `/home/adam/projects/veilid-vnet` is empty.

The user settled the scope on 2026-12-12:
- an owner-only bench;
- stock binaries on the kernel only, with no upstream router work for now;
- as the first deliverable, **five VMs with one Veilid node each, peering in isolation, so that developers can watch the network's flows and connection details.**

Spike S11 ran that exact shape on a stock playground the same day (§3, Appendix A):
- all five nodes reached public readiness;
- the DHT and all five transports worked between VMs;
- nothing outside the simulated network was reachable;
- every captured packet decoded to its sender and recipient node.

§9 lists what is still open.

The work comes from the GitLab issue **"Veilid needs large scale network simulation"** (opened 2024-11-05 by Christien Rioux; Appendix C). A Discord comment said to read the bootstrap document on the `0.6.0-pre` branch. No `bootstrap.md` exists on any branch; the match is `BOOTSTRAP-SETUP.md` at the repository root (§4.3).

Everything below was checked against `upstream/0.6.0-pre` at **`a2da5d82`** (2026-12-11), fetched on 2026-12-12 into `/home/adam/projects/veilid`.

---

## 1. Goal

There is **one playground with five VMs, `veilid-01` to `veilid-05`.** Each VM runs one stock `veilid-server`, and together the five form a private Veilid network that can't reach, or be reached from, the real one. It is a place to see what a Veilid network does on the wire:
- who talks to whom;
- over which transport;
- how often, and how much;
- what each node believes about its peers.

**The bare minimum (milestone 1)** is that the five nodes connect as peers. Each reaches `AttachedFull` with public readiness and four live peers, and any VM's terminal shows it. The monitoring views (§4.4) come after that, one milestone each.

**Not in scope now:** more than five nodes, NAT, latency models, and the issue's in-tree virtual router. Appendix B keeps the measured route to more nodes (network namespaces, spike S1). Appendix C keeps the router findings for when that track starts.

## 2. Decisions

| Decision | Status |
| --- | --- |
| An owner-only bench for the user. | **settled** (user, 2026-12-12) |
| **Sized for the free tier:** five VMs at 1 vCPU and 512 MiB each, 5 vCPU and 2.5 GiB in all. S14 ran the whole network that way as a free-tier user. `veilid-01` grows to 1 GiB only when the dashboard arrives (P6). The user's premium account removes the time limits; the size doesn't change. | **settled** (user: run on very little); measured (S14) |
| Stock Veilid binaries on the Linux kernel only. No work on the in-tree virtual router now (Appendix C). | **settled** (user) |
| **Five VMs, one node each, no namespaces.** Each VM is a Veilid "machine". Five is also the smallest network Veilid accepts as working: four nodes attach but never become ready (§3). | **settled** (user); the minimum is measured |
| Addressing: each VM keeps its platform address (`172.16.0.x`). It also gets `170.64.0.1N/24` and **`2a03:b0c0:0:N00::1/48`** on `eth0`, plus an IPv6 default route through a gateway that doesn't exist, which Veilid needs (§3). Each node gets **its own IPv6 /56**: Veilid bans and limits IPv6 by /56, so shared prefixes let one node's ban cut IPv6 to all of them (S15, S16). The shared /48 keeps them on-link. | measured (S11, S16) |
| Bootstrap: `veilid-01` is the only bootstrap. It runs the 0.6.0 payload ceremony, unsigned, at every boot, and the others list it by IP address. Bootstrap uses UDP and TCP. WSS is off and WebTransport stays on (§4.3). | measured (S1, S11, S12) |
| **Isolation is three layers (§4.6).**<br>(1) Every `veilid-server` run goes through systemd with `IPAddressDeny=any` and `IPAddressAllow` for loopback and **exactly the five sim addresses**. That covers the node and both ceremony commands.<br>(2) A VM-wide nftables policy drops every new outbound connection except to the playground network, the five sim addresses and IPv6 link-local. The clock-sync service is the one exception.<br>(3) An ephemeral network key, so the nodes can't even understand a live Veilid node's envelopes.<br>Layers 1 and 2 each block the Internet alone. A boot-time check proves both before the network counts as ready. | measured (S11, S13, S15) |
| **An ephemeral `network_key_password`:**<br>• `veilid-01` makes a random 40-character password the first time the VM boots, keeps it for the VM's life, and serves it only on the playground network.<br>• Nodes 2 to 5 fetch it before each start.<br>• Nothing is in the image, and every new session has a new key.<br>The key XORs each envelope's sender and recipient IDs. `vnet names` recovers the XOR bytes from one captured envelope, so the packet view still names every node (§4.4.2). This replaces the earlier "no network key" decision, on the user's condition that the key be ephemeral and never static in the image. | measured (S15); meets the user's condition |
| **Every key is made at run time, and nothing static ships in the image.** Each node generates its keypair at first start. `veilid-01` makes its own before the ceremony, and makes the network key. The network is **unsigned** (`bootstrap_keys: []` on every node, a mode `BOOTSTRAP-SETUP.md` documents), so no signing key has to reach the other VMs. The ID-to-name map is built at run time from the node's own peer table (§4.4.1). | **settled** (user: run time if feasible); measured (S12, S15) |
| **Three monitoring views, built in this order:** Veilid's own view (`veilid-cli` and `vnet status`), the packet view (`tshark` with a Veilid dissector), then a dashboard (an exporter per VM, VictoriaMetrics and Grafana) (§4.4). | **settled** (user: packets before the dashboard) |
| The code lives in `/home/adam/projects/veilid-vnet` (created by the user; empty, no remote yet). | **settled** (user) |
| Go for in-house tools: `vnet` (CLI) and `vnet-exporter`. The dissector is Lua, Wireshark's plugin language. | proposed |
| One rootfs image serves all five VMs, and each VM takes its role from its hostname (S11: the hostname is the machine name). | proposed |
| The user runs every image build. The implementing agent prepares the sources and does the playground work through `labctl`. | proposed (same as Broken Loki) |

## 3. What the five-VM spikes showed (S11 to S16, 2026-12-12)

S11 used `labctl playground start flexbox -f five-vm.yaml`: five `ubuntu-26-04` VMs at 2 vCPU and 2 GiB each, with binaries copied in by `labctl cp`, and nothing registered in the account. A four-VM run on the stock `mini-lan-ubuntu` playground came first. S12 and S13 each used a fresh premium play of the same shape. S14 to S16 used fresh plays started with `--as-free-tier-user` at 1 vCPU and 512 MiB per VM. Appendix A has the commands.

| Finding | Detail |
| --- | --- |
| **Extra addresses on `eth0` reach the other VMs** | With `170.64.0.11` to `.15` and `2a03:b0c0::11` to `::15` added beside the platform addresses, every VM could ping every other over both families. The platform network didn't filter the extra addresses. (S16 later moved IPv6 to one /56 per node.) |
| **IPv6 needs a default route** | With a global IPv6 address and no IPv6 route, every node sat in `Attaching` with 0 peers. The bootstrap's PublicInternet stage was `NeedsRelays`, with `Need Relay Transports: WTD/IPV6, WS/IPV6, WTS/IPV6, UDP/IPV6, TCP/IPV6`. Veilid checks outbound reachability by connecting UDP sockets to `192.0.2.1:9` and `2001:db8::1:9` (seen in `ss`), so a route has to exist. After `ip -6 route add default via 2a03:b0c0::1 dev eth0 onlink` and a restart, the first node checked was `AttachedFull` within 50 s, and all four within 90 s. |
| **Four nodes never become ready** | On four VMs, every node reached `AttachedFull` with 3 peers, but `public_internet_ready` stayed false. The outbound stage stayed `NeedsBootstrap`, and each node re-ran bootstrap every minute. A node needs at least four live PublicInternet peers (`MIN_BOOTSTRAP_CONNECTIVITY_PEERS = 4`, `routing_table/routing_domains/public_internet/controller/state.rs:6`). In a network of four, each node knows only three. |
| **Five nodes do** | On five VMs, all five were `AttachedFull`, publicly ready (`ReadyToPublish` / `ReadyToOperate`) and had 4 peers each within 90 s of starting. Peers used a mix of TCP and UDP over IPv4. |
| DHT across VMs | A record created and set on `veilid-02` was opened and read back, with a forced get, on `veilid-05` in 52 ms. |
| **Every transport works node to node** (S10 passed) | Pings from `veilid-02` to `veilid-03`: UDP 517 µs, TCP 358 µs, WS 509 µs, WTS 332 µs, WTD 311 µs. So WebTransport carries traffic in self-signed mode, with no CA. |
| Isolation | A process with the unit's IP filter reached `170.64.0.12`, but not `1.1.1.1` or the platform gateway `172.16.0.1`, on kernel 6.1.194. (S13 then closed the rest of the VM too; §4.6.) |
| **No network key, readable headers** | With `network_key_password` removed on all five, the network reached readiness again. Every captured envelope's sender and recipient fields decoded to the nodes' own IDs. For example, `21TfFx>wN6dYa` is `veilid-03` → `veilid-01`. (S15 brought back an ephemeral key, and showed the names can still be recovered.) |
| Wire framing | Over 20 s on `veilid-03`: UDP carried 132 datagrams starting an `ENV0` envelope plus 70 continuation fragments. TCP carried 132 frames starting `VL` + `ENV0`, and 144 segments continuing earlier frames. There was no QUIC (WebTransport carries traffic only when asked) and no receipts. Formats are in §4.4.2. |
| Cost of a node | 11 MiB of cgroup memory, 31.7 MiB RSS (mostly the shared 32 MB binary), and 16 threads on 2 vCPU. Two minutes after start, Veilid reported 15.6 KB/s down and 10.7 KB/s up on average, peaking at 37 and 43 KB/s. |
| Per-peer counters in the kernel | Two nftables dynamic sets keyed on peer address and protocol, with `counter`, counted every flow with no per-peer rules. For example, over 15 s `veilid-04` received 84 TCP packets (51,650 bytes) and 30 UDP packets (52,650 bytes) from `veilid-02`. Ran on nftables 1.1.6. |
| `veilid-cli` | `veilid-cli -p /srv/vnet/ipc/0 -e entries` prints the routing table and exits. Anything that isn't a CLI command goes to the debug API, so it is `-e entries`, not `-e "debug entries"`. It built in 1 min 40 s once `veilid-server`'s dependencies were cached. |
| Ceremony | It finished at once on the VMs, because their DNS answers the PTR lookup quickly (`NXDOMAIN`). It still needs `--bootstrap-hostname 170.64.0.11`, or the dump fails with "No reverse DNS name". |
| Node IDs persist | A restart kept each node's ID, because the keys are kept in its storage directory. |
| Dead end: macvlan | A second node on one VM, in a namespace behind a macvlan device, worked over IPv6 but needed relays for every IPv4 transport. The cause wasn't investigated. Growing past five nodes uses S1's veth design instead (Appendix B). |
| Manifest detail | Tab `id`s need at least 3 characters (`t1` is rejected with a validation error). |
| **S13: isolation, measured layer by layer** (a fresh five-VM play) | Seven probes from `veilid-01`, using plain tools and never pointing Veilid at the real network: DNS for `bootstrap-v1.veilid.net`, TCP to `1.1.1.1:443`, ICMP to `1.1.1.1`, ICMP to an unused `170.64.0.50`, ICMPv6 to `2606:4700:4700::1111`, and ICMP and ICMPv6 to a sim peer. Results by layer (Appendix A):<br>• **No fences:** DNS, TCP and ICMP to the Internet worked, which shows the probes work. `170.64.0.50` didn't answer, so packets to unused addresses in the range stay on the playground network, and the platform doesn't proxy-ARP. The playground has no IPv6 Internet path at all.<br>• **Node filter only (exact addresses):** everything blocked except the sim peer.<br>• **VM-wide policy only, as root outside any unit:** everything blocked except the sim peer.<br>• **Both layers:** the same.<br>`labctl ssh` kept working under the VM-wide policy. With both layers on and the ceremony inside the filter, all five nodes were `AttachedFull` and publicly ready with 4 peers. Logging the policy's drops by sending user found only `systemd-timesyncd` (UID 997) DNS lookups, and nothing from `veilid-server` (UID 0). 13 drops before logging began weren't attributed; at about 73 bytes each, they're the size of DNS queries. |
| **Clock sync under the policy** | With `meta skuid systemd-timesync accept`, `timesyncd` resolved `ntp.ubuntu.com`. It tried IPv6 first, because the IPv6 default route Veilid needs points at a gateway that doesn't exist, then fell back to IPv4 and synced (offset 16.9 ms). With `precedence ::ffff:0:0/96 100` in `/etc/gai.conf`, it goes straight to IPv4 (offset 72 µs). Clocks matter: Veilid drops envelopes more than 10 s old. |
| **S12: run-time keys, unsigned network** (a fresh five-VM play) | `veilid-01` generated its node keypair at boot. It ran `--dump-bootstrap-records` and `--sign-bootstrap-payload` with only an empty line on stdin, which means no signing key, and got an unsigned `2|...` payload. Every node had `bootstrap_keys: []` and no network key, and nodes 2 to 5 had no keys in their config. All five were `AttachedFull`, publicly ready, with 4 peers each, 80 s after starting. `veilid-01` advertised `BOOT`, and `veilid-03` learned the payload one second after it started. One node's `GetState` peer list (node IDs beside `170.64.0.1N` addresses) gave the whole ID-to-VM map. `dialinfo` labels even the unsigned payload `signed <time>`, so that word doesn't show whether a signature exists. |
| **S14: the free tier** | The platform accepted five VMs at 1 vCPU and 512 MiB each from `--as-free-tier-user`, and reported `tier: free`, `maxPlayTime: 60m` and `maxIdleTime: 20m`. Each VM shows 469 MiB. With S13's fences and S15's key on, all five nodes were `AttachedFull`, publicly ready and had 4 peers within about 85 s of starting. Per node over 60 s: 10 MiB cgroup memory (24 MiB peak), 30 MiB RSS, 14 threads, and 4 to 8 millicores. Each VM still had 338 to 351 MiB available. A DHT write on `veilid-02` read back on `veilid-05` in 127 ms (52 ms on 2 vCPU). Platform notes say `--as-free-tier-user` may not match today's real free tier exactly, but these numbers leave wide headroom either way. |
| **S15: an ephemeral network key** | At boot `veilid-01` made a random 40-character password in tmpfs and served it with a one-file HTTP server on `172.16.0.2:9151`. Nodes 2 to 5 fetched it on the first try, and the whole network formed with it (the S14 row).<br>• **Headers:** none of 371 captured envelopes had a raw sender field equal to a real node ID; the key hides them. XORing one envelope's sender field with that sender's known ID gave the key bytes. With those, the sender and recipient of **all 371** decoded to real nodes.<br>• **Separation:** with a different key, `veilid-05` sat in `Attaching` with 0 peers, while the other four dropped it and stayed ready.<br>• **Bans:** see the next row. |
| **A wrong key gets a node banned for an hour** | The other nodes recorded `FailedToDecodeEnvelope` punishments for `veilid-05`'s IPv4 address and its **IPv6 /56**, with `punishment_duration_min: 60`. Restoring the right key didn't help within 2 minutes. `veilid-cli -e "punish clear"` on the four others brought it back, ready with 4 peers, 6 s later. Nothing in the last 400 lines of the receivers' info logs mentioned the bans, so the debug command is the only place they show. |
| **S16: one IPv6 /56 per node** | With all five in `2a03:b0c0::/64`, that /56 ban (shown as `2a03:b0c0:0:ff:ffff:…`, the prefix with its host bits set) covered every node's IPv6 at once. With `2a03:b0c0:0:N00::1/48` instead, neighbour discovery worked across the /56s, all five were ready, and `veilid-01` pinged `veilid-03` over UDP and TCP IPv6. A wrong key on `veilid-05` then banned only `2a03:b0c0:0:500::/56`, and IPv6 between the others kept working (UDP 589 µs, TCP 404 µs). |
| One node down, four left (partial P5) | While `veilid-05` was shut out in S15, the other four stayed `ReadyToOperate` for at least 2.5 minutes. Their routing tables still counted it as a live, reliable entry, so they didn't fall back to `NeedsBootstrap` within that time. |

## 4. Design

### 4.1 Machines and addresses

| VM | Platform | Sim IPv4 | Sim IPv6 | Role | Size |
| --- | --- | --- | --- | --- | --- |
| `veilid-01` | `172.16.0.2` | `170.64.0.11` | `2a03:b0c0:0:100::1` | bootstrap node; network-key server; VictoriaMetrics and Grafana (milestone 3) | 1 vCPU, 512 MiB; 1 GiB from milestone 3 (P6) |
| `veilid-02` | `172.16.0.3` | `170.64.0.12` | `2a03:b0c0:0:200::1` | node | 1 vCPU, 512 MiB |
| `veilid-03` | `172.16.0.4` | `170.64.0.13` | `2a03:b0c0:0:300::1` | node | 1 vCPU, 512 MiB |
| `veilid-04` | `172.16.0.5` | `170.64.0.14` | `2a03:b0c0:0:400::1` | node | 1 vCPU, 512 MiB |
| `veilid-05` | `172.16.0.6` | `170.64.0.15` | `2a03:b0c0:0:500::1` | node | 1 vCPU, 512 MiB |

That is 5 vCPU and 2.5 GiB (3 GiB from milestone 3). S14 ran exactly this as a free-tier user, and a node used 10 MiB of memory and under 10 millicores. The packet view's `tshark` and the dashboard's services take more than the node does, which P6 measures.

**Why these addresses.** Veilid joins the PublicInternet routing domain only from addresses that look global. `ipv4addr_is_global` (`veilid-tools/src/ip_extra.rs:110`) rejects private, CGNAT, documentation and benchmarking ranges, so the platform's `172.16.0.0/24` can't be used. `170.64.0.0/24` and `2a03:b0c0::/48` belong to DigitalOcean (the in-tree router's default config uses neighbouring blocks). Here they are on-link, so packets to them stay on the playground network: S13's ping to an unused `170.64.0.50` went nowhere. All three isolation layers allow only the five addresses in use, not the whole ranges (§4.6).

**Why a /56 per node.** Veilid's address filter treats an IPv6 /56 as one host, for its connection limits and for punishments. With all five nodes in one /64, one node's ban cut IPv6 to every node (S15). So each node sits in its own /56 (`2a03:b0c0:0:N00::/56`), with its address on a shared on-link /48, so neighbour discovery still works (S16).

### 4.2 Boot: one image, role from the hostname

These are systemd units in the image, in this order:

1. **`vnet-net.service`** (oneshot, before the network is used) reads N from the hostname. Then it:
   - loads the VM-wide egress policy (§4.6);
   - adds the two sim addresses and the IPv6 default route;
   - loads the nftables flow counters (§4.4.3).

   The image's `/etc/gai.conf` prefers IPv4, because the IPv6 default route leads nowhere beyond the sim addresses.
2. **The network key.**
   - **On `veilid-01`:** `vnet-netkey.service` (oneshot, `ConditionHost=veilid-01`) makes a random 40-character password the first time the VM boots, in `/var/lib/vnet/netkey` (mode 600). It keeps it for the VM's life, so a reboot or a node restart never changes it under the others. Then `vnet-keyserve.service` (`vnet keyserve`) serves that one file on `172.16.0.2:9151`, answering only `172.16.0.0/24` clients.
   - **On nodes 2 to 5:** `vnet-getkey.service` (oneshot, `ConditionHost=!veilid-01`) fetches the key into `/run/vnet/netkey`, retrying until `veilid-01` answers. `veilid.service` has `Requires=` and `After=` on it, so it runs again before every start. It has no `RemainAfterExit`, so it goes inactive after each run, and the next start of `veilid.service` pulls it in again.
     - **It must be a separate unit.** `veilid.service`'s IP filter is cgroup BPF, which also covers its `ExecStartPre` commands, even with the `+` prefix, so a fetch there couldn't reach `172.16.0.2`. In S15 the fetch ran outside the node's unit.
     - `vnet config` then reads `/etc/vnet/netkey.override` if it exists (§4.5), else `/run/vnet/netkey`.
     - The key travels only on the playground network, which only the five VMs share.
   - **A new session means a new VM,** so a new key. Nothing about it is in the image.
   - **Why the key must never change under a running node:** a node with the wrong key is banned by the others for 60 minutes (S15). The cure is `veilid-cli -e "punish clear"` on each of the other four, after which the node rejoins in seconds.
3. **`vnet-ceremony.service`** (oneshot, `ConditionHost=veilid-01`) does three things:
   - makes the bootstrap's node keypair on first boot, in `/var/lib/vnet/keys/` (it is needed in the config before the node line can be dumped);
   - runs §4.3's unsigned ceremony;
   - writes the `2|...` payload into the bootstrap's config.

   It runs at every boot, because the node line carries dial info that is only known at run time. The dump starts a full node for a moment, so this unit carries the same `IPAddressDeny`/`IPAddressAllow` as `veilid.service`. The cgroup filter covers its child processes, and S13 ran the ceremony this way.
4. **`veilid.service`** runs `veilid-server -c /var/lib/vnet/veilid-server.conf` with:
   - `LimitNOFILE=65536`;
   - `IPAddressDeny=any`;
   - `IPAddressAllow=127.0.0.0/8 ::1/128`, plus `170.64.0.11/32` to `170.64.0.15/32` and `2a03:b0c0:0:100::1/128` to `2a03:b0c0:0:500::1/128`, the five sim addresses only;
   - `Restart=on-failure`.

   `vnet config` renders the config from the hostname as an `ExecStartPre`. Only `veilid-01`'s config carries keys and the payload. Nodes 2 to 5 have empty key lists, so each generates a keypair at first start and keeps it in its storage. They don't wait for `veilid-01`: they log "Waiting for bootstrap..." and retry until it answers.
5. **The init task** on `veilid-01` polls `vnet ready`. That exits 0 when the local node is publicly ready, has four live entries, **and `vnet fence-check` passes** (§4.6). A failing init task retries every second, so it only ever polls.

The rendered config, in the parts that matter (Appendix A has the spike's version):

```yaml
client_api: { ipc_enabled: true, ipc_directory: '/srv/vnet/ipc', network_enabled: false }
logging:
  file: { enabled: true, path: '/var/log/vnet/veilid-server.log', level: info }
core:
  storage: { directory: '/srv/vnet/storage' }
  protected_store: { always_use_insecure_storage: true, allow_insecure_fallback: true }
  network:
    upnp: false
    detect_address_changes: false
    network_key_password: '<ephemeral, made on veilid-01 at first boot>'   # §4.2 step 2
    routing_table:
      public_keys: ['VLD0:<run-time public key>']    # veilid-01 only; [] elsewhere (generated at first start)
      secret_keys: ['VLD0:<run-time secret key>']    # veilid-01 only; [] elsewhere
      bootstrap: ['170.64.0.11']
      bootstrap_protocols: ['UDP', 'TCP']
      bootstrap_keys: []                # unsigned network: no signing key anywhere
      bootstrap_records: ['2|...']      # veilid-01 only, written by vnet-ceremony
      serve_direct_bootstrap: true      # veilid-01 only
    protocol:
      wss: { connect: false, listen: false }
      # webtransport left at its default (listening, self-signed): turning it off deadlocks (§4.3)
```

### 4.3 The 0.6.0 bootstrap, and what it requires here

`BOOTSTRAP-SETUP.md` on `0.6.0-pre` replaces DNS TXT records with a **signed payload**:
1. Make one signing keypair per network.
2. Each bootstrap prints its `node|...` line with `--dump-bootstrap-records`, with the signing keypair on stdin.
3. `--sign-bootstrap-payload --bootstrap-payload-lifetime none` turns those lines into one `2|...` payload.
4. Every bootstrap carries the payload in `bootstrap_records`. Other nodes learn it from the bootstraps.

`veilid-server` reads piped stdin with `read_line` (it uses `rpassword` only on a terminal), so the ceremony runs unattended.

**This network is unsigned (S12).** Both commands read signing keypairs from stdin, one per line, ended by an empty line. An empty line alone means none: the dump leaves out the signed legacy line, and the payload comes out unsigned. A node with `bootstrap_keys: []` skips the signature check and takes every peer a bootstrap offers (`network_manager/bootstrap/direct_bootstrap/mod.rs:78-131`). `BOOTSTRAP-SETUP.md` warns that such a node can't tell which network it reached. Here the isolation layers answer that: the only reachable addresses are the five VMs, and only nodes with this session's network key can decode anything (§4.6). Moving to a signed network later takes three changes:
- generate a signing key on `veilid-01`;
- feed it to both commands;
- get its public half to the other four over the platform network before they start.

What else the ceremony requires here:

- **No DNS.** `bootstrap` entries may be IP literals, which are "dialed with no DNS lookup".
- **Bootstrap over UDP and TCP, not WSS or WebTransport.** The default `bootstrap_protocols` is `['WSS', 'WTS']`, and serving those needs a CA-signed certificate. Veilid's TLS clients trust only the bundled Mozilla roots (`protocol/ws.rs:12`, `protocol/webtransport.rs:307`), so a private CA would never be trusted.
- **WebTransport must still listen (measured in S1).** `RelayRequirements::new` (`routing_table/routing_domains/relay_requirements.rs:41`) starts from every protocol except WSS, and drops only those the node has direct dial info for. With WebTransport off, a node needs relays for `WTS` and `WTD`. A bootstrap in that state never serves, and the whole network sits at 0 peers. S11 then showed WebTransport carrying pings between nodes in self-signed mode.
- **`--bootstrap-hostname <IP>`** is needed whenever the bootstrap's address has no PTR record. The default build also prints the 0.5.x TXT lines, which name the host.
- **The bootstrap's public addresses must be on its own interfaces,** which holds here.
- `dev-setup/dev-network-setup.md` and `doc/config/veilid-dev-*-config` predate all this. They use a DNS-named bootstrap with no payload, and set `dht.min_peer_count`, a key 0.6.0 no longer has.

### 4.4 Watching the network: three views

| View | Milestone | Tool | Answers |
| --- | --- | --- | --- |
| Veilid's own | 1 | `veilid-cli` (TUI and one-shot) on every VM; `vnet status` | What does each node believe: attachment, readiness, peers, latency, reliability, routing-table buckets, transport health? |
| Packets | 2 | `tshark` with `veilid.lua`; `vnet watch`, `vnet pcap` | What is actually on the wire: which node to which, which transport, how big, how often, fragmented or not? |
| Dashboard | 3 | `vnet-exporter` on each VM, VictoriaMetrics, Grafana | How does the whole network change over time: peer graph, bytes per pair and protocol, attach and ready timelines? |

#### 4.4.1 Veilid's own view (milestone 1)

- **`veilid-cli`** is built from the same commit and installed on every VM. With no arguments it opens its TUI against the local node. `veilid-cli -e <command>` runs one command and exits.
- **The debug commands worth knowing** go in the welcome text:
  - `entries`: the routing table, each peer's reliability and latency percentiles, and its capabilities;
  - `nodeinfo`: the node's own stats and routing-table health per domain;
  - `peerinfo`: its published peer info;
  - `dialinfo`: its addresses, plus the PublicInternet inbound and outbound stages and any relay needs;
  - `network stats`;
  - `transport stats`;
  - `ping <node>/<UDP|TCP|WS|WTS|WTD>/IPV4`;
  - `record ...`;
  - `route ...`;
  - `chaos ...`;
  - `transport disable ...`.
- **`vnet names`** writes `/run/vnet/nodes.tsv` (node ID, VM name). It takes the local node's `GetState` peer list, where each peer's node IDs sit beside its `170.64.0.1N` or `2a03:b0c0:0:N00::1` address, and maps the address to `veilid-0N` by the fixed plan in §4.1. One node's table covers all five (S12). Keys are made at run time, so the map is made at run time too: `vnet status` and `vnet watch` refresh it when they start, and then every 30 s.
- **`vnet status`** (Go) prints the local node's state and readiness, and one line per peer: VM name, node ID, transport and address, average latency, and bytes each way. `vnet status --all` asks the other four VMs' exporters once milestone 3 exists. Before then it covers the local node only. Any VM's view already lists the other four as live peers.

#### 4.4.2 The packet view (milestone 2)

The wire formats a dissector needs, checked against live traffic in S11:

| Layer | Format | Source |
| --- | --- | --- |
| UDP datagram | An 8-byte fragment header: byte 0 is `0x01`, byte 1 is reserved, then sequence (u16 BE), offset (u16 BE) and total message length (u16 BE), then the chunk. Offset 0 starts a message. QUIC (WebTransport) shares port 5150, and its first byte has a top bit set (`& 0xC0`). | `veilid-tools/src/assembly_buffer.rs:14,381` |
| TCP stream | `'V' 'L'`, then the length as u16 **little-endian**, then the message | `protocol/tcp.rs:67` |
| WS | Expected: the message in a binary WebSocket frame, after an HTTP upgrade on path `/ws` of port 5150 (the dial info is `ws|<addr>:5150/ws`). Not yet seen on the wire; P4 checks. | `protocol/ws.rs` |
| Envelope (`ENV0`) | Magic `ENV0`, crypto kind (`VLD0`), size u16, timestamp u64 (µs), nonce [24], sender ID [32] at `0x2A`, recipient ID [32] at `0x4A`, then the encrypted body and a 64-byte signature. With a network key, the nonce and IDs are XORed with it. | `veilid-core/src/crypto/envelope/mod.rs:27-46,429` |
| Receipt (`RCP0`) | A separate signed format, used for return receipts | `veilid-core/src/crypto/receipt/` |

- **`veilid.lua`** is a Wireshark Lua dissector for UDP and TCP port 5150:
  - It reassembles TCP frames with `dissect_tcp_pdus`.
  - It shows the fragment header on every UDP datagram, and the envelope on the first fragment.
  - It decodes the magic, crypto kind, size, timestamp, and sender and recipient IDs.
  - **It un-XORs the IDs with the network key bytes.** The key XORs the nonce and both ID fields with the same 32 bytes. `vnet names` recovers them from one envelope captured from a known peer address: the sender field XOR that sender's node ID. It then checks them against the recipient field, which must decode to the local node, and writes them to `/run/vnet/netkey.xor`. The dissector reads that file as a preference. S15 recovered the bytes from one packet, and they decoded all 371 captured envelopes. Deriving them from the password instead would mean reimplementing Veilid's `derive_shared_secret`, which isn't needed.
  - It names the sender and recipient from `/run/vnet/nodes.tsv`, and shows a short ID for any node not in the map.
  - It hands QUIC to Wireshark's own dissector as flow-only.
  - The body is encrypted, so RPC operation types aren't visible. Sizes and timing still show a lot: status pings are small, DHT values are large, and fragments mark messages bigger than the MTU.
- **`vnet watch [--peer veilid-03] [--proto udp]`** wraps `tshark -i eth0 -X lua_script:/usr/share/vnet/veilid.lua -Y veilid -T fields ...`. It prints one line per message, for example `22:15:41.201  veilid-03 → veilid-01  UDP  ENV0  1,180 B  frag 1/2`.
- **`vnet pcap 60s`** writes a capture file to fetch with `labctl cp`. The same `veilid.lua` loads in desktop Wireshark.
- **Limits:**
  - Each VM sees only its own traffic, so watching all five means five terminal tabs, or the dashboard.
  - WebTransport is QUIC, encrypted end to end, so its flows show but its envelopes don't.
  - WS frames need a decode-as rule for port 5150 (P4).

#### 4.4.3 The dashboard (milestone 3)

- **Kernel flow counters.** `vnet-net.service` loads an nftables table with two dynamic sets, `peers_in` and `peers_out`. Their elements are `ip saddr . meta l4proto` and `ip daddr . meta l4proto` for the sim prefix, with `counter`, plus the IPv6 equivalents. That is the S11 ruleset.
- **`vnet-exporter`** (Go, one per VM, listening on `172.16.0.x:9150`, outside the node's IP filter):
  - It reads the node over its IPC socket every 5 s: `GetState`, plus debug `entries`, `network stats` and `transport stats`. A Unix socket isn't subject to the unit's IP filter.
  - It reads the flow counters with `nft -j list set`.
  - It serves Prometheus metrics, and `/state` JSON for `vnet status --all`.
  - It only reads. Experiments (`chaos`, `transport disable`) are run with `veilid-cli` on the node's own VM.
- **Metrics:**
  - `veilid_attachment_state`, `veilid_public_internet_ready`, `veilid_peers`;
  - `veilid_bytes_per_second{dir}`;
  - `veilid_peer_latency_seconds{peer,stat}`;
  - `veilid_peer_transfer_bytes_total{peer,dir}`;
  - `veilid_routing_entries{domain,state}`;
  - `veilid_transport_health{transport}`;
  - `vnet_flow_bytes_total{peer,proto,dir}` and `vnet_flow_packets_total{peer,proto,dir}`.

  Every series carries `node`, and peers are labelled with VM names.
- **VictoriaMetrics** (single node, on `veilid-01`) scrapes the five exporters over the platform network. **Grafana** (on `veilid-01`, `allow_embedding = true`) appears in an `http-port` tab, with three dashboards:
  - **Network:** a Node Graph panel with the five nodes, coloured by state, and ten edges, each with bytes per second and average latency. A table lists each pair's protocol split. Building Node Graph frames from VictoriaMetrics series is the fiddly part (P3).
  - **Flows:** bytes per second per pair and protocol. It sets the kernel's counters beside Veilid's own transfer stats, so two independent measurements sit together.
  - **Node:** one node's attachment and readiness timeline, rates, latency per peer, routing-table counts and transport health.
- **Logs:** one file per node in `/var/log/vnet/`, read with `vnet logs`. They aren't shipped anywhere in this scope.

### 4.5 Things to watch (milestone 4)

`docs/tour.md` will hold short experiments, each saying where to look. The welcome text points to it.

| Do | Where | What to look for |
| --- | --- | --- |
| `systemctl restart veilid` on `veilid-03` | `vnet watch` on `veilid-01`; Network dashboard | It contacts the bootstrap first, then fans out to the others; edges come back one by one |
| `record create 1` and `record set` on `veilid-02`, then `record open` and `record get <key> 0 force` on `veilid-05` | `vnet watch` on both | Larger envelopes, sometimes fragmented, travelling to the nodes closest to the key |
| `transport disable udp` on `veilid-03` | Flows dashboard | That node's pairs move from UDP to TCP |
| `chaos` loss on `veilid-04` | `entries` on the others | Latency spread and reliability change for that one peer |
| `systemctl stop veilid` on `veilid-05` | `dialinfo` and `entries` on the others | Its entry stays "live" in the others' tables for a while, so they stay `ReadyToOperate`: at least 2.5 minutes in S15. P5 measures how long before they notice, and whether they then drop to `NeedsBootstrap` (four live peers are the minimum, §3). |
| On `veilid-05`, `echo wrong > /etc/vnet/netkey.override` and `systemctl restart veilid`. (`vnet config` uses that file instead of fetching the key. Delete it and restart to undo.) | `entries` and `punish list` on the others; `vnet watch` | Its envelopes stop decoding. The others ban its IPv4 address and its IPv6 /56 for 60 minutes (`FailedToDecodeEnvelope`), and it sits at 0 peers. With the right key back, `punish clear` on the others lets it rejoin within seconds (S15). |
| `ping <node>/WTS/IPV4` | `vnet watch` | A QUIC flow appears on port 5150 |
| `route allocate`, then `route test` | `vnet watch` on several VMs | Private-route traffic through intermediate nodes |
| `appmessage <node> hello` | `vnet watch` on both | One small envelope each way |

### 4.6 Isolation from the real Veilid network

**The question:** can any node here reach a live Veilid node on the public Internet? It would need three things:
- the address of a live node;
- a path for packets to that address;
- a shared language once there.

Layers 1 and 2 close the first two at the network level, each on its own. Layer 3, the ephemeral network key, closes the third. A live node uses the main network's empty key, so neither side could decode the other's envelopes. S15 showed that a mismatched node is shut out and banned.

| Path to a live node | Closed by | Evidence |
| --- | --- | --- |
| Learning a live node's address: the default bootstrap `bootstrap-v1.veilid.net`, or peers from the real network | The config lists only `170.64.0.11`. A node's DNS lookups are blocked by both layers, and the only reachable peers are the five. | S13: the DNS probe was blocked under each layer |
| A managed node, or the ceremony, sending to anything outside the five | **Layer 1:** the systemd IP filter (cgroup BPF) on `veilid.service` and `vnet-ceremony.service`, allowing exactly the five sim addresses plus loopback | S11, S13 |
| A `veilid-server` started by hand, outside those units, even as root | **Layer 2:** the VM-wide egress policy below | S13: a root shell outside any unit was blocked |
| Other addresses in the borrowed ranges | They're on-link and don't leave the playground network. Both layers also allow only the five. | S13: `170.64.0.50` was unreachable even with no fences |
| IPv6 | The playground has no IPv6 Internet path, and both layers apply too | S13 baseline |
| Inbound from the Internet | The VMs have no public inbound path, and the plan exposes no port. The node's filter also drops ingress from anything but the five. | By design. Not testable without exposing a port. |
| Talking to a live node, if every path above failed | **Layer 3:** the session's ephemeral network key. Envelopes from a node with another key fail to decode, and the sender is banned for 60 minutes. | S15: a node with a different key got 0 peers and was banned |

The VM-wide policy is S13's ruleset, plus the clock exception, with the drop log built in:

```text
table inet vnet_egress {
  chain out {
    type filter hook output priority 0; policy drop;
    oif "lo" accept
    ct state established,related accept          # replies only: terminals, labctl ssh, scrapes
    meta skuid "systemd-timesync" accept         # clocks: Veilid drops envelopes older than 10 s
    ip daddr 172.16.0.0/24 accept                # the playground network (exporters, Grafana)
    ip daddr 170.64.0.11-170.64.0.15 accept
    ip6 daddr { 2a03:b0c0:0:100::1, 2a03:b0c0:0:200::1, 2a03:b0c0:0:300::1, 2a03:b0c0:0:400::1, 2a03:b0c0:0:500::1 } accept
    ip6 daddr { fe80::/10, ff02::/16 } accept    # neighbour discovery
    counter limit rate 10/minute log prefix "vnet-drop " flags skuid
  }
}
```

- **Nothing on the VMs reaches the Internet,** so everything needed ships in the image: no `apt`, `pip` or `curl` at run time. Terminals and `labctl ssh` keep working (S13). To get the Internet on one VM for a while, `nft delete table inet vnet_egress` removes layer 2 until the next boot. Layer 1 still fences the managed nodes. There's deliberately no toggle command.
- **`vnet fence-check`** repeats S13's probes on every boot, as part of `vnet ready`, so the network never counts as ready unless the fence holds. The probes are DNS for the real bootstrap, TCP and ICMP to `1.1.1.1`, an unused range address, and public IPv6, all of which must fail, plus a sim peer, which must answer. They run twice: as a plain root process (layer 2), and under the node's IP properties (layer 1). It also checks that `systemctl show veilid` carries the expected `IPAddressDeny`/`IPAddressAllow`. For layer 3 it checks that the rendered config has a `network_key_password` of 40 characters. From milestone 3 the exporter repeats the check every 5 minutes as a metric.
- **What this doesn't cover:** root on a VM can turn all three layers off on purpose. The check proves the state at boot, and later while the exporter runs, not against a deliberate change.
- **The network key's own exposure:** it lives in `/var/lib/vnet/netkey` on `veilid-01` and in each node's rendered config. It crosses only the playground network, and it dies with the session. Anyone with a shell on a VM can read it. That's fine, because it only separates this network from others; it protects no secrets.

## 5. Playground

### 5.1 Manifest sketch

```yaml
kind: playground
# Registered name: labctl appends an id on `playground create`. Keep it here.
name: veilid-vnet
base: flexbox
title: Veilid five-node network (0.6.0)
playground:
  networks:
    - name: local
      subnet: 172.16.0.0/24
  machines:
    - name: veilid-01
      users:
        - name: root
          default: true
          welcome: |
            Veilid five-node network. `vnet status` shows this node's peers;
            `veilid-cli` opens Veilid's own UI. Things to try: /usr/share/vnet/tour.md
      drives:
        - source: oci://ghcr.io/lpmi-13/veilid-vnet-rootfs:v1@sha256:<digest>
          mount: /
          size: 20GiB
      network: { interfaces: [ { address: 172.16.0.2/24, network: local } ] }
      resources: { cpuCount: 1, ramSize: 512MiB }   # 1GiB from milestone 3 (P6)
    - name: veilid-02           # veilid-03 to -05 the same, at .4 to .6
      users: [ { name: root, default: true } ]
      drives:
        - source: oci://ghcr.io/lpmi-13/veilid-vnet-rootfs:v1@sha256:<digest>
          mount: /
          size: 20GiB
      network: { interfaces: [ { address: 172.16.0.3/24, network: local } ] }
      resources: { cpuCount: 1, ramSize: 512MiB }
  tabs:
    - { id: term-01, kind: terminal, name: veilid-01, machine: veilid-01 }
    - { id: term-02, kind: terminal, name: veilid-02, machine: veilid-02 }   # ... to term-05
    - { id: grafana, kind: http-port, name: Network, machine: veilid-01, number: 3000 }   # milestone 3
  initTasks:
    network_ready:
      name: network_ready
      machine: veilid-01
      init: true
      user: root
      timeout_seconds: 300
      run: vnet ready      # a poll: a failing init task retries every second
  accessControl: { canList: [owner], canRead: [owner], canStart: [owner] }
```

Until the image exists, the same five-machine shape runs on stock `ubuntu-26-04` drives with `labctl playground start flexbox -f`, as S11 did. That registers nothing in the account.

### 5.2 Image

There is one ghcr package, with a new tag for every publish, pinned by digest, because the platform caches images by tag.

| Stage | Base | Produces |
| --- | --- | --- |
| `veilid-build` | `rust:1.100.1` (by digest) | `veilid-server` and `veilid-cli` at the pinned commit, `--release`. Locally (`-j 6`, 8 cores), `veilid-server` took 12 min 36 s with full LTO and one codegen unit, and `veilid-cli` took 1 min 40 s more. Cache the cargo registry and target directory in the builder. |
| `go-build` | `golang:1.27.5` | `vnet` and `vnet-exporter` (static) |
| final | `ghcr.io/iximiuz/labs/rootfs:ubuntu-26-04` | the binaries (no keys: they are all made at run time); `tshark` (installed with `DEBIAN_FRONTEND=noninteractive`) and `veilid.lua`; nftables (in the base image); VictoriaMetrics and Grafana with datasource and dashboards (milestone 3); the units of §4.2; the §4.6 egress policy; `/etc/gai.conf` preferring IPv4; `tour.md`; self-checks at the end |

Carried over from earlier labs:
- run `chmod -R go-w` on the sources before building, because the umask reaches `/etc`;
- make the new ghcr package public before the first start;
- check it with `DOCKER_CONFIG=<empty dir> docker manifest inspect`.

### 5.3 Sessions

- **On the user's premium account,** plays last up to 480 minutes, with a 480-minute idle limit.
- **On the free tier** (S14: `maxPlayTime: 60m`, `maxIdleTime: 20m`), hitting either limit destroys the play. Platform notes say an open web terminal counts as activity, but `labctl ssh` and port traffic don't.
- **Either way, a session is cheap to repeat.** Nodes come up from scratch at every start, with a new network key. Five nodes were ready about 85 s after starting, even at 1 vCPU and 512 MiB. P2 measures the whole cold start with the image.

## 6. Build sequence

| Milestone | Work | Done when |
| --- | --- | --- |
| **0. Set up** | In `/home/adam/projects/veilid-vnet` (created by the user, empty), run `labctl skills install --agent claude`, and write the layout below. | The skills are listed |
| **1. Five peers** (the bare minimum) | `vnet config` (with `/etc/vnet/netkey.override`), `vnet keyserve`, `vnet getkey`, `vnet names`, `vnet status`, `vnet ready`, `vnet fence-check`; the §4.2 units and the §4.6 egress policy; all at 1 vCPU and 512 MiB; tried first on a stock five-VM flexbox through `labctl cp`. Then the Dockerfile, manifest and `publish.sh`. **Hand-off:** the user runs `publish.sh`. The first run creates the playground (`labctl playground create veilid-vnet --base flexbox -f playground/manifest.yaml`) and records its registered name. | A fresh start passes `network_ready` with no manual steps, and `veilid-cli -e entries` on any VM lists four live peers |
| **2. Packet view** | `veilid.lua` with golden tests against a capture from milestone 1, which has the network key on (P1); key-byte recovery in `vnet names`; `vnet watch`, `vnet pcap` | `vnet watch` on `veilid-03` names all four peers and labels UDP, TCP and QUIC |
| **3. Dashboard** | nftables counters, `vnet-exporter`, VictoriaMetrics, Grafana and the three dashboards (P3) | The Network dashboard shows five nodes and ten edges, and the Flows dashboard agrees with `vnet_flow_*` |
| **4. Tour** | `docs/tour.md`, with every row of §4.5 tried on the playground (P5) | Each step shows what the table says, or the table is corrected |

```text
veilid-vnet/
  cmd/vnet/, cmd/vnet-exporter/, internal/{veilidapi,config,flows,names}/, go.mod, go.sum
  dissector/         veilid.lua, testdata/*.pcap, golden output
  playground/        Dockerfile, manifest.yaml, publish.sh, units/, nftables/, grafana/
  docs/              tour.md, spike-results.md
```

## 7. Spikes

Done:

| # | Question | Result |
| --- | --- | --- |
| S0 | Does an iximiuz VM kernel have namespaces, veth, nftables, netem and VXLAN? | **Passed** 2026-12-12 (Appendix B) |
| S1 | Do 101 stock nodes in namespaces on one VM form a network? | **Passed** 2026-12-12 (Appendix B) |
| S10 | Does WebTransport carry traffic between nodes in self-signed mode? | **Passed** 2026-12-12 in S11: WTS and WTD pings in about 0.3 ms |
| S11 | Do five VMs with one node each form a ready, isolated network? What do the wire, the kernel and `veilid-cli` show? | **Passed** 2026-12-12 (§3, Appendix A) |
| S12 | Can every key be made at run time, with an unsigned payload, and no key or static map shipped? | **Passed** 2026-12-12 (§3) |
| S13 | Can any node, the ceremony, or a hand-run `veilid-server` reach the Internet? Does the network still form with exact-address filters and a VM-wide egress policy? | **Passed** 2026-12-12: no Internet under either layer, and the network formed (§3, §4.6) |
| S14 | Does the network run within free-tier limits? | **Passed** 2026-12-12: 1 vCPU and 512 MiB per VM; a node uses 10 MiB and 4 to 8 millicores (§3) |
| S15 | Does an ephemeral network key, made at boot and shared over the playground network, work? Can the packet view still name nodes? What happens on a mismatch? | **Passed** 2026-12-12: the network formed, 371 of 371 envelopes were named, and a mismatched node was shut out and banned for 60 minutes (§3) |
| S16 | Does one IPv6 /56 per node, on a shared /48, keep neighbour discovery working and confine a ban to one node? | **Passed** 2026-12-12 (§3) |

Left for this scope, each run on a stock or milestone-1 playground and destroyed afterwards:

| # | Question | Pass | Fallback |
| --- | --- | --- | --- |
| P1 | Does `veilid.lua` decode a real capture: TCP reassembly, UDP fragments, envelope fields, names? | Golden output matches S11's sniffer counts | Decode only first fragments and whole TCP frames, and say so |
| P2 | Cold start with the image: from `playground start` to `network_ready` | under 3 minutes with the image cached | Start the nodes before the exporter and Grafana |
| P3 | Can a Grafana Node Graph panel be built from VictoriaMetrics series (nodes and edges frames through transforms)? | Five nodes and ten edges with stats, and no plugin | The exporter on `veilid-01` serves nodes and edges JSON for the Infinity datasource |
| P4 | What does `tshark` show for WS on port 5150 with a decode-as rule, and can `veilid.lua` sit under it? | Envelopes inside WS frames are named | Label WS flows only |
| P5 | When one of five nodes stops, how long before the other four stop counting it as live? Do they then fall back to `NeedsBootstrap`, and how long until they recover once it restarts? S15 saw them stay ready for at least 2.5 minutes. | Times recorded in the tour | Reword the tour step |
| P6 | At milestone 3, how much memory does `veilid-01` need with the node, the key server, VictoriaMetrics and Grafana? How much does `tshark` add on any VM in milestone 2? | `veilid-01` fits 1 GiB and the others stay at 512 MiB with `vnet watch` running | Move VictoriaMetrics and Grafana to a small sixth VM |

## 8. Versions

The rule is the newest LTS line where a project has one, and otherwise the latest stable release. Checked 2026-12-12.

| Component | Version | Note |
| --- | --- | --- |
| Veilid | `0.6.0-pre` at `a2da5d82` (2026-12-11) | Unreleased; the crates still say 0.5.8. Move to the `v0.6.0` tag when it exists. |
| Rust | 1.100.1 (2026-11-25) | No LTS line. The workspace's `rust-version` is 1.95.0. |
| Ubuntu (rootfs) | 26.04 LTS (`rootfs:ubuntu-26-04`, reports 26.04.1) | Kernel 6.1.194 comes from the platform |
| Go | 1.27.5 (2026-12-08) | No LTS line |
| Wireshark (`tshark`) | 4.6.4, the Ubuntu 26.04 package | **Exception:** a 5.0.0 release on 2026-12-02 is reported (wireshark.org news) but unconfirmed, and isn't packaged for 26.04. The dissector uses only the Lua API both lines have. Re-check at build. |
| nftables | 1.1.6, from the base image | S11 |
| VictoriaMetrics | v1.158.0 (2026-12-07) | **Exception:** the LTS lines ship only as Enterprise builds, so this uses the latest open-source stable |
| Grafana | 13.4.0 (2026-12-08) | No LTS line |

## 9. Questions for the user

All answered on 2026-12-12:

1. **Repository:** `/home/adam/projects/veilid-vnet`, which the user created.
2. **Network key:** first "none is fine". Then the user asked for an ephemeral key, with nothing static in a public image. S15 made one work, so the plan uses it (§2, §4.2).
3. **Keys:** made at run time if feasible, and shipped in the public image only if not. S12 showed run time works, through an unsigned network, so no key ships (§2, §4.3).
4. **After milestone 1:** packets first, then the dashboard.
5. **Resources:** the nodes should run on very little. S14 ran the network within free-tier limits, so the plan is sized for that (§2, §4.1).

None are open. New ones go here as the milestones raise them.

## Appendix A. How S11 ran (2026-12-12)

- **Four VMs first:** stock `mini-lan-ubuntu` (`node-01` to `-04`, 2 vCPU and 4 GiB each). It showed the IPv6 route requirement and the four-node limit (§3), then was destroyed.
- **Five VMs:** a flexbox manifest with five `ubuntu-26-04` machines at 2 vCPU and 2 GiB, and terminal tabs `term-1` to `term-5`. It was started with `labctl playground start flexbox -f five-vm.yaml --title veilid-five-vm-spike`, and destroyed afterwards.
- **Binaries:** `veilid-server` and `veilid-cli` built locally from `a2da5d82` with default features, then copied with `labctl cp`.
- **Per VM** (N = 1 to 5):

```bash
ip addr add 170.64.0.1$N/24 dev eth0
ip addr add 2a03:b0c0::1$N/64 dev eth0 nodad                 # S16 changed this to 2a03:b0c0:0:${N}00::1/48
ip -6 route add default via 2a03:b0c0::1 dev eth0 onlink     # without it: 0 peers (§3)
```

- **Ceremony on `veilid-01`,** then each node:

```bash
SIGN=$(veilid-server --generate-key-pairs=VLD0 | grep -oE 'VLD0:[^:]+:[^ ]+')     # VLD0:PUB:SECRET
printf '%s\n\n' "$SIGN" | veilid-server -c boot.conf --dump-bootstrap-records \
    --bootstrap-hostname 170.64.0.11                                          # -> node|...
printf '%s\n\n' "$SIGN" | veilid-server -c boot.conf --sign-bootstrap-payload \
    --bootstrap-payload-lifetime none 'node|...'                              # -> 2|...
systemd-run --unit veilid -p LimitNOFILE=65536 -p IPAddressDeny=any \
    -p 'IPAddressAllow=127.0.0.0/8 ::1/128 170.64.0.0/24 2a03:b0c0::/64' \   # S11's whole-range allow list; S13 narrowed it to the five addresses (§4.6)
    veilid-server -c /srv/vnet/veilid-server.conf
```

- **Config:** as in §4.2. The first run had a network key; the second removed it on all five and restarted them.
- **S12** was a fresh five-VM play, started with `labctl playground start flexbox -f five-vm.yaml --title veilid-s12-runtime-keys` and destroyed afterwards. It used the same steps with three changes:
  - no signing keypair was made;
  - `printf '\n' |` fed both ceremony commands;
  - every config had `bootstrap_keys: []`.
- **S13** was another fresh five-VM play (`--title veilid-s13-isolation`, destroyed afterwards). It ran three steps:
  1. **Baseline:** after adding the sim addresses, and before any firewall, the seven probes ran on `veilid-01` twice: once with no fence, then under `systemd-run --wait --pipe` with the exact-address IP properties.
  2. **VM-wide policy:** with the policy loaded on all five VMs, the probes ran as root outside any unit, then under the IP properties again.
  3. **Fenced nodes:** both ceremony commands ran under `systemd-run --wait --pipe` with the same properties, then the five nodes started.

  The probe scripts used only `getent`, bash's `/dev/tcp` and `ping`. To attribute the policy's drops, a `log prefix "vnet-drop " flags skuid` rule was added on two VMs.
- **S14 and S15** shared one play: `five-vm.yaml` with `cpuCount: 1` and `ramSize: 512MiB`, started with `--as-free-tier-user --title veilid-s14-free`, and destroyed afterwards. It ran these steps:
  1. **Set up each VM:** the sim addresses, `/etc/gai.conf`, and S13's policy plus the clock exception.
  2. **Make and serve the key:** `veilid-01` ran `head -c 32 /dev/urandom | base64 | tr -d '/+=' | head -c 40 > /run/vnet/netkey`, and served a copy with `python3 -m http.server 9151 --bind 172.16.0.2` as a transient unit.
  3. **Fetch the key:** nodes 2 to 5 fetched it with Python's `urllib`, retrying.
  4. **Start the network:** the S13 node script, with `network_key_password` added.
  5. **Measure:** memory came from `MemoryCurrent` and `MemoryPeak`, and CPU from `CPUUsageNSec` over 60 s.
  6. **Recover the key:** a sniffer recovered the key bytes as §4.4.2 describes.
  7. **Shut one node out:** `veilid-05` got a random wrong key, was restored, and then `punish clear` ran on the others.
- **S16** was a fresh free-tier play (`--title veilid-s16-ip6-prefix`, destroyed afterwards). It repeated S14 and S15 with `2a03:b0c0:0:N00::1/48` and the matching exact allow lists. Then `veilid-01` pinged the other VMs with `ping -6`, and pinged `veilid-03` with `ping <id>/UDP/IPV6` and `/TCP/IPV6`, before and after the wrong-key ban on `veilid-05`.
- **Checks:**
  - **State:** a 40-line Python client on each node's IPC socket sent `GetState` and `Debug` requests (`dialinfo`, `entries`, `nodeinfo`, `network stats`).
  - **Isolation:** `systemd-run --wait --pipe` with the same IP properties ran `ping` to a sim peer, `1.1.1.1` and `172.16.0.1`.
  - **Packets:** the stock image has no `tcpdump`, so a 90-line Python `AF_PACKET` sniffer on `eth0` classified port-5150 packets by the framing in §4.4.2 and decoded the envelope IDs.
  - **Kernel flows:** the nftables sets of §4.4.3.
  - **DHT:** `record create 1` and `record set` on one node, then `record open` and `record get <key> 0 force` on another.

## Appendix B. Growing past five nodes: network namespaces (S0, S1)

Not in scope now. These are the measurements for when it is.

- **S0 kernel probe** (stock `ubuntu-26-04`, 4 vCPU, 10,021 MiB, kernel 6.1.194): namespaces, veth, bridge, IPv6, nftables masquerade inside a namespace, `sch_netem` (80 ms ± 20 ms set, about 70 ms measured), VXLAN and WireGuard all work. `ulimit -n` in a shell is 1024. Create a veth under a temporary name and rename it inside the namespace; `ip link add eth0 netns X ...` fails with "File exists".
- **S1, 101 nodes on one VM:**
  - **Topology:** an `inet` namespace with forwarding on and no default route. Node *i* was in namespace `n<i>`, with `170.64.<i>.2/24` and `2a03:b0c0:<i>::2/48`, and each was run with `systemd-run -p NetworkNamespacePath=/run/netns/n<i>`.
  - **Timing:** building the namespaces took 7 s, and starting 100 units took 11 s. All 101 were `AttachedFull` with 64 peers each within 2 min 20 s.
  - **Cost:** 18.4 MiB of cgroup memory per idle node (1,858 MiB in all) and about 3 millicores each at steady state. The load average reached 2.5 during start-up.
  - **DHT:** set 25 ms; open plus forced get 41 ms.
  - **Isolation:** `1.1.1.1`, `8.8.8.8` and `172.16.0.2` were unreachable from a node.
  - **Detour:** the bootstrap needed `--bootstrap-hostname`, because PTR lookups with no DNS took 24 s to fail.
- **Rough capacity:** about 350 nodes per 10 GiB VM by memory, and about 500 per playground. CPU under DHT load is unmeasured and probably the real limit. `TOKIO_WORKER_THREADS=1` could cut threads per node.
- **The design sketched then:**
  - Scenarios written in the router's own YAML (allocations, networks, blueprints, templates, machines, profiles, models), expanded by a Go `vnetctl` into `ip -batch`, `nft -f` and `tc -batch` files.
  - NAT gateways as namespaces with nftables `masquerade` (port-restricted) or `random,fully-random` (symmetric). Address-restricted isn't native to Linux NAT.
  - netem per network uplink.
  - A VXLAN backbone to spread nodes over several VMs.
- **Open questions:**
  - S2: scale and CPU at 50, 100 and 200 nodes.
  - S3: whether Veilid classifies each nftables NAT as intended.
  - S4: VXLAN MTU between VMs.
  - S5: miniupnpd in a gateway.
  - S6: `veilid-python` tests through `VEILID_SERVER_IPC`.
  - S8: netem against the router's `$internet` model.
- **Don't use macvlan** for a second node on a VM (§3); use veth pairs to a bridge, as S1 did.

## Appendix C. The issue and the in-tree virtual router (not pursued now)

**The issue, in short.** Christien's plan has these parts:
- A virtual network adapter that shims Veilid's network code, so many nodes run "in a box".
- A router server in `veilid-tools` that allocates addresses and networks, passes packets and simulates NAT.
- One router per machine, or many machines connected to a central router.
- `veilid-server` options to connect to a router.
- Later, profiles that mirror the real Internet's share of relayed nodes and NAT types.

It is meant to replace Docker-based setups (per-process overhead) and Shadow (no IPv6).

**State on `0.6.0-pre`** (read and built 2026-12-12):

| Piece | State | Evidence |
| --- | --- | --- |
| Router config language (allocations, networks, blueprints, templates, machines, profiles, models) | Written and validated. The default config has two bootstraps, a relay pool, five server templates, and `$lan` and `$internet` models. | `veilid-tools/src/virtual_network/router_server/config.rs`, `default_config.yml` |
| Global state manager (address pools, allocation, NAT records) | Written, about 5,000 lines, with no tests | `router_server/global_state_manager/` |
| Router transport (TCP 5149, WS 5148) | Frames with `BytesCodec`, which keeps no message boundaries on a stream | `router_server/mod.rs:315`, `router_client.rs:589` |
| Server processor | **All 18 request kinds are `todo!()`**, so the first request panics | `router_server/server_processor.rs:121-191` |
| `RouterClient`, virtual sockets | Written. One process-wide `DEFAULT_MACHINE`, and one router round trip per receive. | `router_client.rs`, `machine.rs` |
| veilid-core integration | **None.** `network.virtual_network` is read nowhere outside tests. | grep |
| veilid-server integration | `server.rs:76` reads `inner.core...`, but the binding is `settingsr`. It has been broken since 2025-02-10. | `veilid-server/src/server.rs` |
| Build | `cargo check -p veilid-server --features virtual-network`: **147 errors**. That is 19 type errors from drift, 79 undeclared `instrument` cfg lints, and 50 unused variables. Default features build cleanly. | Rust 1.96, 2026-12-12 |
| History | One "checkpoint merge of network-shim branch" (`a2b0214b`, 2025-02-10), then incidental edits only | `git log --all` |

**If that track starts,** ask Christien first whether unpushed network-shim work exists. Then the merge requests, in order:
1. Update the dev-network docs for 0.6.0.
2. Make it build, add CI for the feature, and fix `inner` → `settingsr`.
3. Length-delimited framing.
4. Allocation requests.
5. The UDP/TCP data plane with models and NAT.
6. A `Machine` per `VeilidCore`, with the socket shim points in `socket_tools.rs`, `webtransport_quinn_runtime.rs`, `igd_manager.rs` and `network_state.rs`.
7. `--virtual-router` in veilid-server.
8. Bootstrap payloads in the router (needs design).
9. A test-only extra-trust-roots option for WSS and WebTransport bootstrap.

Separately, **raise the WebTransport deadlock (§4.3) as an issue now.** With WebTransport off, a new network whose bootstrap has it off never starts. That applies to any small private network, not just simulations.

## References

- Issue: "Veilid needs large scale network simulation" (GitLab, veilid/veilid, opened 2024-11-05 by Christien Rioux)
- `BOOTSTRAP-SETUP.md`, `dev-setup/dev-network-setup.md`, `doc/config/veilid-dev-*-config` on `upstream/0.6.0-pre` (`a2da5d82`)
- Readiness rule: `veilid-core/src/routing_table/routing_domains/public_internet/controller/state.rs` (`MIN_BOOTSTRAP_CONNECTIVITY_PEERS`)
- Wire formats: `veilid-tools/src/assembly_buffer.rs`, `veilid-core/src/network_manager/network/native/protocol/{tcp,ws}.rs`, `veilid-core/src/crypto/envelope/mod.rs`
- Debug commands: `veilid-core/src/veilid_api/debug.rs` (`help` lists them); `veilid-cli -e <command>`
- Wireshark Lua dissectors: `dissect_tcp_pdus` for TCP reassembly
- Router: `veilid-tools/src/virtual_network/`, `veilid-tools/src/bin/virtual_router/`
- Plan format and playground conventions: `BROKEN_LOKI_CHALLENGE_PLAN.md`; platform notes in this project's memory
