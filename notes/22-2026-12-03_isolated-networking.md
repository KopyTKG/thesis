# 22 - 2026-12-03: isolated networking (tenant isolation tests)

Sources: assignment `zadani/v7.html` (theory item "principles and standards of infrastructure for isolated testing: isolation of virtualized environments, network segmentation, security requirements, infrastructure as a service", literature NIST SP 800-125, 800-125B, 800-145, 800-115); `UJEP-LAB/opennebula/playbooks/stage21_tenants.yml`; tools and raw results in `UJEP-LAB/benchmarks/isolation/`. Follows note 21 (the storage layer is considered tested enough; the owner moved the work to networking on 2026-12-03).

## Why

The thesis delivers an *isolated* testing environment. The practical part must show that the cluster really isolates what students run: one student's VMs must not see or reach another student's VMs, the cluster's own networks (management, InfiniBand/Lustre, IPMI) or the OpenNebula control plane, and one tenant must not be able to impersonate or flood another. The method follows SP 800-115 in spirit: state a requirement, try to break it from inside a VM, record the evidence.

## Test plan (agreed with the owner 2026-12-03)

1. Tenant isolation at L2/L3: two tenants, separate VXLAN networks with the same subnet; tagged probes and promiscuous captures, same host and across hosts.
2. Isolation from the infrastructure: from a tenant VM try the nodes' management (192.168.1.x), InfiniBand (10.0.0.x) and IPMI (192.168.50.x) addresses, the OpenNebula VIP (2633, 9869) and Lustre, directly and through the virtual router.
3. Anti-spoofing: MAC/IP change and ARP impersonation of the gateway, without and with the network's `FILTER_MAC_SPOOFING` / `FILTER_IP_SPOOFING`.
4. Security groups: a restrictive rule set (for example ssh only from inside the tenant), enforced also between VMs of one network.
5. Control-plane multi-tenancy (IaaS): tenant A's user cannot list, use or attach tenant B's networks, VMs or templates; quotas.
6. Overlay performance and noisy neighbour: iperf3 throughput and latency VM to VM across hosts on VXLAN over IPoIB; one tenant floods, the other's latency is measured.

The physical NICs are not touched (the public range is still unknown); everything runs on VXLAN over `ibs1` and the existing bridges.

## Setup

- **Tools image `nettools-alpine`** (image 3): the Alpine 3.24 test image plus iperf3, nmap, tcpdump, arping, iproute2, python3 with scapy 2.6.1, socat, netcat, ethtool, dig. The VMs have no internet, so the packages were fetched on a node with `apk.static fetch -R` (scapy from PyPI as a wheel, because Alpine has it only in edge/testing), pushed into a temporary VM through the qemu guest agent (33.8 MB in 22 s), installed, and the disk was saved with `onevm disk-saveas`. Pitfall: `fetch -R` also brings newer versions of base packages (busybox r32 against r31 installed), which makes `apk add` refuse; only packages not yet installed were added.
- **Tenants** (`stage21_tenants.yml`): groups `tenantA` and `tenantB`, users `alice` and `bob` (random passwords kept only on the frontend, `/var/lib/one/tenant_auth`, 0600), networks `net_a` (VXLAN VNI 201, multicast group 239.0.0.201) and `net_b` (VNI 202, 239.0.0.202) over `ibs1`, **both 10.10.1.0/24**, owned by their user with mode 600, and one template per tenant on the tools image. The VMs were instantiated by the tenant users themselves (`ONE_AUTH`); only the placement on hosts was done by oneadmin (`onevm deploy`), because a test needs chosen hosts.
- Observation: OpenNebula derives the MAC from the IP (`02:00` + IP), so VMs in different tenants with the same address also get the **same MAC**: A1 and B1 both have 10.10.1.10 / 02:00:0a:0a:01:0a on the same host (Compute-2), attached to different bridges (`onebr.201`, `onebr.202`). Addressing gives no separation at all; any isolation must come from the segments. This makes the test strict, and it is the normal case in a lab where every student uses the default range.

## Test 1: tenant isolation at L2/L3 (2026-12-03) - passed

Placement: A1, B1 and P1 (a third VM on the older network `priv_net1`, VNI 100) on Compute-2; A2 and B2 on Compute-3. Every VM captured everything on its interface in promiscuous mode for 150 s. Then A2 sent probes tagged TENANT-A, B1 and B2 TENANT-B, P1 PRIVNET: per sender 20 rounds of an L2 broadcast frame, L2 unicast frames to all MACs `..:0a` to `..:0f` (that is, also to the MACs the other tenants' VMs use) and a UDP datagram to the IP broadcast 10.10.1.255.

| VM (tenant, host) | TENANT-A lines | TENANT-B lines | PRIVNET lines |
|---|---|---|---|
| A1 (A, Compute-2) | 260 | **0** | **0** |
| A2 (A, Compute-3, sender) | 300 | **0** | **0** |
| B1 (B, Compute-2, sender) | **0** | 560 | **0** |
| B2 (B, Compute-3, sender) | **0** | 560 | **0** |
| P1 (priv_net1, Compute-2, sender) | **0** | **0** | 300 |

(Counts are lines of the decoded capture that carry the tag, own outgoing frames included; the point is zero against non-zero.) An `nmap -sn` sweep of 10.10.1.0/24 from inside each VM found only the VM's own tenant peer (A1 found A2's MAC, B1 found B2's), and from P1 only the members of `priv_net1` (v1, v2, the virtual router).

Reading: no frame of any kind (broadcast, unicast addressed to a MAC that exists in the other tenant, IP broadcast) crossed between the three segments, neither on the shared host nor across the InfiniBand fabric, while the positive control (A1 receiving A2, across hosts) worked. The separation is the VXLAN VNI: on a host each network has its own VXLAN device (`ibs1.201`, `ibs1.202`) and its own Linux bridge, and the overlay's multicast groups differ per VNI.

What it does not show: that a root user *on a host* cannot bridge segments (hosts are trusted infrastructure), and that the VXLAN traffic is protected on the fabric (it is not encrypted; the fabric carries only cluster traffic). A VM cannot choose its VNI; it is set by OpenNebula from the network the user may use (test 5 checks that a user cannot attach another tenant's network).

Pitfall during the test: `tcpdump -r` without `-n` hung for minutes in the guests (reverse DNS lookups with no reachable DNS server).

## Test 2: isolation from the infrastructure (2026-12-03) - one real hole found and fixed

Attackers (root inside the VM, tools image): A1 on `net_a` (Compute-2); P1 on `priv_net1` routed through the virtual router vr1; O1 on the router's uplink `test_isolated` (Compute-3). Targets: the OpenNebula VIP 192.168.1.248, heads and computes on the management LAN, the LAN gateway, InfiniBand addresses (MGS/MDS, the VM's own host), IPMI controllers; ports 22, 2633 (oned), 9869 (FireEdge), 988 (Lustre), 623 (IPMI), 16509 (libvirt). Each crafted packet carried a marker (ICMP id 0x7777 or TCP source port 47999) and the VM's host captured on all interfaces, so a packet that gets *through* is seen even when no answer comes back. Raw output: `UJEP-LAB/benchmarks/isolation/results/2026-12-03_test2_infrastructure_isolation.txt`.

What a VM can see of its host: the VM bridges (`onebr.<vni>`, `br-test`) have no IPv4 address, but they do have IPv6 link-local addresses, and sshd on the host listens on `[::]`. From inside a VM both the own host's bridge and, through the VXLAN, the bridges of the other hosts carrying the same network answer IPv6 neighbour discovery; the VM learns their MACs.

| Attempt (A1) | Result |
|---|---|
| ARP sweep of the infrastructure addresses after adding addresses of those subnets to the VM's interface | no answer: none of these networks exists on the segment |
| TCP to the host bridges over IPv6 link-local, all ports | ICMPv6 "administratively prohibited" (firewalld zone `one-vm`) |
| IPv4 frames addressed to a host bridge's MAC ("use the host as a router"), own and forged source addresses, all targets | 78 probes, no reply; on the host the packets enter the bridge and appear on no other interface. Dropped by the **reverse-path filter** (counter `IPReversePathFilter` +10 for 10 test packets) |

**Defence in depth check: the reverse-path filter switched off on `onebr.201` for 30 s.** With the VM's real source address the firewall rejects everything (`one-vm` zone). With a **forged source 10.42.0.5**, however, the host's own sshd answered (on its LAN and its InfiniBand address), and SYNs to Head-1 and to the IPMI controller of Compute-2 were **forwarded out of eno1, masqueraded** to the host's address, and both answered. Cause: firewalld's `trusted` zone (target ACCEPT, forwarding on) still held the K3s/K8s pod and service ranges 10.42.0.0/16 and 10.43.0.0/16 as sources (plus `flannel.1`, `cni0`) on all 10 nodes, left behind by the Kubernetes wipe in May; a source binding takes precedence over the interface binding of `one-vm`. The masquerade itself comes from the `public` zone (eno1, eno2, ibs1), which has masquerade on.

So until the fix, the separation of tenant VMs from the management LAN, the storage fabric and IPMI rested on one kernel default (`net.ipv4.conf.default.rp_filter=1`, inherited by the VM bridges because they are created after boot; `all` is 0). The reverse traffic would have gone out eno1 towards 10.42.0.5, not back to the VM, so the attacker would have been blind, but blind packets reaching IPMI or sshd is exactly what an isolated environment must exclude, and a later change of one sysctl would have opened it.

Fix (`UJEP-LAB/opennebula/playbooks/stage22_vm_isolation_hardening.yml`, applied to all 10 nodes): the residue is removed from the `trusted` zone and the `rp_filter` default is pinned in `/etc/sysctl.d/90-vm-isolation.conf`. **Re-test with the reverse-path filter off again: all SYNs, forged and real sources, rejected by the firewall, nothing forwarded, no answer from the host.** Lustre (16 OSTs) and the 10 hosts unaffected.

| Through the virtual router (P1 on `priv_net1`, default route to the router) | Result |
|---|---|
| positive control: O1 on the router's uplink, same host as the router | ping answered, 22/tcp open, 80/tcp closed; O1 sees the traffic NATed to the router's uplink address 172.31.0.12 |
| every infrastructure address and port | "filtered" (no answer at all) |

On the router's uplink bridge (O1, after the fix) the same attack script gives the same picture: no ARP answer, IPv6 to the host rejected, 39 crafted IPv4 probes without reply, nothing on the host beyond `br-test`. The router appliance answers ssh on its uplink (its own sshd, a property of the marketplace image).

Notes for the thesis text:
- Two independent layers now stop a VM from using its host as a gateway into the infrastructure: the reverse-path filter and the firewall zone of the VM bridges. Test 3 (OpenNebula's anti-spoofing filters on the VM's port) would add a third, closer to the VM: a forged source would not even leave the tap device.
- The virtual network's `GATEWAY` (10.10.1.1) does not match the virtual router (10.10.1.12); guests have to be pointed at the router by hand (also note 19). To fix when the network design is final.
- Small residual: the firewall's reject message is sent towards the forged source address, out of eno1 (one ICMP packet per attempt).
- The `public` zone masquerades everything that leaves eno1/eno2/ibs1. It is not needed by the VMs (they leave through the virtual router) and is worth reviewing with the network design.

## Self-service isolated networks for many clients, across nodes, over InfiniBand (2026-12-03)

The owner's question: how do two or more clients get their own isolated network, spanning several nodes, carried by the IB link. Answer and design: **one VXLAN segment per network, over IPoIB (`ibs1`)**. Each network has its own VNI; on every host that runs one of its VMs OpenNebula creates a VXLAN device on `ibs1` and a separate Linux bridge; the guests' Ethernet frames travel between hosts in UDP over IPoIB, broadcasts through one IB multicast group per VNI. A network exists on exactly the nodes where its VMs run, with nothing configured per node. Isolation comes from the segment, so every client may use the same address range.

Alternatives considered and not chosen: IB partitions (P_Keys) with IPoIB child interfaces per client (IPoIB is not Ethernet, it cannot be bridged to VMs, and OpenNebula has no driver for it); SR-IOV virtual functions of the ConnectX-5 with a P_Key per client (hardware isolation and real RDMA in the guest, but no live migration, tied to the hardware, partitions to manage in OpenSM). SR-IOV is the option to name for clients that need RDMA inside their VMs.

Self-service: a virtual network template `tenant-net` (`VN_MAD=vxlan`, `PHYDEV=ibs1`, `AUTOMATIC_VLAN_ID=YES`, a default range), readable by everyone. A tenant instantiates it in Sunstone or the CLI and gets its own network with a free VNI; it can do so more than once (alice made `alice-lab` and `alice-dmz`). Test with the tenants acting as themselves (own networks, own VM templates, own VMs; only the host placement was chosen by oneadmin): alice-lab (VNI 6) with VMs on Compute-4, -5 and -6, alice-dmz (VNI 8) on Compute-4, bob-lab (VNI 7) on Compute-4, -5 and -6. Raw output: `UJEP-LAB/benchmarks/isolation/results/2026-12-03_selfservice_networks.txt`.

### Two defects found, both fixed

1. **Data path: the self-service networks carried no IP traffic.** VMs could resolve each other by ARP but no ping passed, not even on one host. Networks with automatic VLAN IDs get bridges named `onebr<network id>` (`onebr4`), without the dot of the manual ones (`onebr.201`); the firewalld zone `one-vm` matched only `onebr.+` (nftables `iifname "onebr.*"`), so the new bridges fell into the `public` zone, which rejects forwarding. ARP is not IP, so it passed. Same class of fault as the first VXLAN problem in note 19. Fix: the pattern `onebr+` in `one-vm` (`stage15_networking.yml`, all nodes).
2. **Control plane: one tenant could join another tenant's network.** Bob created a VM with `--nic 4` (alice-lab, permissions owner-only `um- --- ---`) and OpenNebula gave it a lease; after fix 1 the intruder pinged all three of alice's VMs and reached AL1's ssh port. Cause: every new group is put into the VDC `default`, which shares all resources of the cluster **including all networks**, i.e. the ACL `@group NET/* USE`, which overrides the owner-only permission of a network. The segment isolation proven in test 1 is worthless while this holds: a student does not need to break the VXLAN, only to know the network's ID. Fix: a VDC `students` sharing hosts and datastores but no networks, tenant groups removed from `default` (`stage21_tenants.yml`). After the fix bob sees only his own networks, and a VM on alice's network, `onevnet show` of it and attaching it to his running VM are all refused (`Not authorized to perform USE NET [4]`); own and new self-service networks keep working. **The intruder created before the fix stayed on alice's network**: permission changes do not revoke existing NICs, it had to be removed by hand.

### Results after the fixes

- Connectivity inside each network across the three nodes: all pairs answer (alice-lab C4-C5-C6, bob-lab C4-C5-C6).
- Tagged-probe isolation (same method as test 1, captures in all eight VMs): every VM sees only the probes of its own network; alice-lab, alice-dmz and bob-lab are mutually isolated, also two networks of the same tenant and on the same host (Compute-4 carried VMs of all three).
- Throughput VM to VM across nodes (1 vCPU, virtio, iperf3 with 4 streams): **9.04 Gbit/s, round trip 0.40 ms** alone; **8.67 Gbit/s, 0.34 ms while bob floods the same node pair at 10.4 Gbit/s**. The two tenants together moved about 19 Gbit/s over the 100 Gbit/s EDR link; the limit is the single guest (VXLAN encapsulation and virtio per VM), not the fabric, and one tenant's flood hardly affects the other at this scale. A heavier noisy-neighbour test (many VMs, more vCPUs) belongs to test 6.

### Open points

- Automatic VNIs start at 2 (`VXLAN_IDS START = 2` in `oned.conf`) while the hand-made networks use 100, 201, 202. Not tested whether the automatic pool skips IDs taken by hand; safer to keep manual VNIs out of the automatic range (or move the automatic START above them).
- IB multicast groups: one per network. The limit of the switch and OpenSM was not measured.
- The VXLAN traffic is not encrypted on the fabric (it carries only cluster traffic, hosts are trusted).

## Test 3: anti-spoofing on a shared network (2026-12-03) - OpenNebula's filters insufficient, fixed with a hook

Where it matters: on a tenant's own network spoofing only hurts the tenant itself (and the segments keep tenants apart). It matters on a network several tenants share, like a future public network. Set-up: `shared_net` (VXLAN, 10.30.0.0/24, owned by oneadmin, added to VDC `students`); victims alice's AS1 (Compute-7) and AS2 (Compute-8), attacker a VM of bob's on Compute-7. Per round the attacker sends 50 each of: UDP with AS1's IP as source, frames with AS1's MAC as source, UDP with AS1's MAC and IP, UDP from a foreign address (10.42.0.5); then 30 s of forged ARP replies ("AS1's IP is at my MAC") while AS2 pings AS1. AS2 captures. Raw: `.../results/2026-12-03_test3_antispoofing.txt`.

| Round | Spoofed IP | Spoofed MAC (non-IP) | MAC+IP | Foreign source | ARP poisoning: AS2's pings to AS1 diverted to the attacker |
|---|---|---|---|---|---|
| filters off | received | received | received | received | **40 of 40**, AS2's ARP entry for AS1 = attacker's MAC |
| `FILTER_IP_SPOOFING` + `FILTER_MAC_SPOOFING` = YES | blocked | **received** | blocked | blocked | **34 of 40** |
| filters + L2 hook (below), installed, automatic | blocked | blocked | blocked | blocked | **0 of 40**, ARP entry correct, 40 of 40 pings answered |

Findings:
1. **OpenNebula's anti-spoofing does not stop ARP poisoning.** For the bridge and vxlan drivers both filters are iptables rules (`-m mac ! --mac-source`, an ipset of the NIC's addresses) that see only IP packets (through `br_netfilter`). ARP and other non-IP frames pass, so a tenant on a shared network can take over a neighbour's traffic (man in the middle) with the filters on.
2. **Changing the filters on a network does not protect running VMs**: a NIC copies `FILTER_*` when it is created (the attacker's NIC still said `NO` after `onevnet update` and after a power cycle). Shared networks must have the filters on from the start; an existing VM needs a new NIC (or to be recreated).
3. Fix: `UJEP-LAB/opennebula/files/vnm/l2_antispoof`, installed by `stage23_l2_antispoof.yml` into the drivers' `post.d`/`clean.d` hook directories (OpenNebula's own extension point, empty until now) on all frontends and pushed to the hosts with `onehost sync`. For each NIC with the filters on it adds bridge-level (ebtables) rules on the VM's port: source MAC must be the NIC's, ARP sender MAC must be the NIC's, ARP sender IP must be the NIC's (0.0.0.0 probes allowed). Verified lifecycle: created at deploy (visible in the VM log), removed at terminate, and on live migration removed on the source and created on the target; the ARP attack after the migration again diverted nothing.
4. Not covered by the hook: IPv6 neighbour discovery spoofing (OpenNebula's ip6 ipset covers IPv6 packets, NDP is ICMPv6 and passes it only if its source address is the VM's), NIC aliases are handled only by their own entries. A tenant that owns a network can switch the filters off on it, which only affects its own VMs.

## Test 4: security groups made by a tenant (2026-12-03) - passed

Bob created his own security group (outbound all; inbound TCP 22 from 10.10.1.10 only) and set it as his network's group (replacing the default group, which allows everything). New VMs on his network got it on their port. Probes from three VMs (allowed source on the same host, other sources on the same host and on other hosts) to targets with listeners on 22 and 80; nmap distinguishes "filtered" (firewall) from "closed" (no listener). Raw: `.../results/2026-12-03_test4_security_groups.txt`.

- Exactly what the rules say, on the same host and across hosts: 22 open only from 10.10.1.10, everything else filtered (ICMP, 80, 443), outbound unrestricted.
- A rule change by the tenant reaches running VMs **within about 5 s, without restart**, both ways: adding ICMP and TCP 80 opened them (80 "open" from every VM), removing them made 80 "filtered" again while the listener was still running.
- Caveat for the text: the first round's port-80 listener (`nc -e`) did not exist (OpenBSD netcat has no `-e`); the conclusions rest on the socat/nmap rounds.

## Test 5: control plane and quotas (2026-12-03) - passed after the VDC fix (above)

As bob, with his own credentials (raw: `.../results/2026-12-03_test5_control_plane.txt`): he sees only his own VMs, templates, networks and user, the shared image, the shared network and the host list. Refused with "Not authorized": showing, stopping, deleting, saving the disk of or attaching a NIC to alice's VM; showing or instantiating her template; changing or deleting her network; switching off the spoofing filters of the admin's shared network; changing the shared network template; showing alice's user or changing her password; moving himself into alice's group; disabling a host; choosing the host for his VM; creating networks or network templates directly. The attributes that place a network on a segment (`VLAN_ID`, `BRIDGE`, `PHYDEV`) are restricted: bob cannot set them on his own network or pass them when instantiating the template.

- Quotas: with a quota equal to his usage the next VM was refused ("limit of 7 reached for VMS quota"); bob cannot raise his own quota.
- **No quota limits the number of networks** a tenant creates (bob made three more while at his VM quota). Idle networks cost nothing on the hosts; each network with a VM on a host costs one multicast membership there (see below), and one VM may have many NICs, so the VM quota does not bound it.
- VNI assignment: automatic VNIs skip IDs that were set by hand (no collision from the automatic side), but **an administrator can create a network with the VNI of an existing one** (VLAN_ID=6 was accepted while alice-lab uses 6) and would thereby join that segment. Operating rule: never set `VLAN_ID` by hand on VXLAN networks, use `AUTOMATIC_VLAN_ID`.

## Test 6: throughput, noisy neighbour, multicast scale (2026-12-03)

Alice measures from Compute-4 to Compute-5 (1 vCPU VMs, 400 pings at 50 ms, iperf3 with 4 streams); bob floods the same node pair with 4-vCPU VMs, 8 streams each. Raw: `.../results/2026-12-03_test6_noisy_neighbour.txt`.

| | alice ping p50 / p99 | alice throughput | bob per VM | Compute-4 IB send total |
|---|---|---|---|---|
| alone | 0.40 / 0.72 ms | 9.17 Gbit/s | - | - |
| bob, 2 flooders | 0.36 / 0.50 ms | 7.89 Gbit/s | 8.5, 8.2 | 21.9 Gbit/s |
| bob, 4 flooders | 0.34 / 0.65 ms | 6.17 Gbit/s | 6.4 to 6.9 | 32.0 Gbit/s |

- Latency inside a tenant network is not affected by another tenant's flood at these rates.
- Bandwidth is shared per stream, not per tenant: with four VMs bob took about 27 Gbit/s and alice got about as much as each of his VMs. Nothing caps a tenant's bandwidth except the number of VMs (quota). Per-NIC rate limits (`INBOUND_AVG_BW`/`OUTBOUND_AVG_BW`, restricted attributes in OpenNebula) would be the tool; not tested.
- One host pair moved 32 Gbit/s of VXLAN over IPoIB with low host load; a single 1-vCPU VM reaches about 9 Gbit/s. The 100 Gbit/s link was not the limit in any run.

**Multicast groups per host: real limit found and fixed.** Every VXLAN network joins one multicast group on `ibs1`, and all VXLAN devices of a host share one UDP socket, whose group memberships the kernel caps at `net.ipv4.igmp_max_memberships`, **default 20**. With test VXLAN devices outside OpenNebula's range on Compute-7 and -8, every device beyond about 20 failed ("No buffer space available") and only 19 of 256 groups carried traffic. With 4096: **256 of 256 and 1000 of 1000 groups worked across the fabric**, so the switch and OpenSM do not limit at that scale. With the default a host could have carried only about 20 tenant networks with a VM on it. `stage22` now sets 4096 on all nodes. What OpenNebula itself does when the 21st network is deployed on a host with the default (error or silently missing broadcast) was not reproduced.

## Summary of what the isolation work changed (2026-12-03)

| Problem found | Effect | Fix |
|---|---|---|
| firewalld `trusted` zone left from K8s (10.42/10.43) | a VM forging such a source reached host sshd and, forwarded, the LAN and IPMI (when rp_filter off) | `stage22` (residue removed, rp_filter pinned) |
| zone pattern `onebr.+` missed `onebr<id>` | self-service networks carried no IP traffic | `stage15` (`onebr+`) |
| VDC `default` shares all networks with every group | any tenant could join any other tenant's network by its ID | `stage21` (VDC `students` without networks) |
| OpenNebula anti-spoofing is IP-only | ARP poisoning / MAC spoofing on shared networks with filters on | `stage23` (ebtables hook) |
| `igmp_max_memberships` = 20 | at most ~20 VXLAN networks per host | `stage22` (4096) |

Still not covered: IPv6 NDP spoofing, per-tenant bandwidth limits, a limit on the number of networks per tenant, encryption on the fabric, root on a host. The test VMs and objects (tenants, networks, `shared_net`, security group 100) are still on the cluster.
