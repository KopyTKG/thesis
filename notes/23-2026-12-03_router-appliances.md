# 23 - Router appliances at the edge of tenant networks (2026-12-03)

## Why

Note 22 showed the isolated tenant networks (VXLAN over IPoIB) are sealed: nothing leaves them. A tenant network that
needs to reach anything outside (the internet, a shared service, another network of the same tenant) needs one
controlled crossing point: a router VM with one leg in the tenant network and one in an upstream network. This note
compares candidates for that VM on the lab. The question is not "which router is best" in general, but which one can
be a safe, self-service edge for a tenant network in OpenNebula.

## Candidates

| | Base | Licence | How OpenNebula configures it |
|---|---|---|---|
| OpenNebula virtual router (Service Virtual Router appliance) | Alpine, keepalived, iptables | free | fully: `onevrouter` object + template context (`ONEAPP_VNF_*`), floating IP from the network |
| MikroTik CHR 7.25.2 | RouterOS | free licence = **1 Mbit/s per interface**; paid levels for more | not: no contextualization, first login forces a password change |
| OpenWrt 25.12.6 (x86-64) | Linux, fw4/nftables | free (GPL) | not: no contextualization |
| OPNsense 26.7 (nano image) | FreeBSD, pf | free (BSD) | not: no contextualization, config in `/conf/config.xml` |

Left out: VyOS (current images only for subscribers), pfSense (needs the interactive installer). Images were fetched
from the vendors' own servers; checksums verified for OpenWrt and OPNsense, MikroTik publishes none.

## Setup

- WAN: `shared_net` (admin network 10.30.0.0/24 with OpenNebula's anti-spoofing filters and the L2 hook from note 22)
  stands in for the real uplink, which is not connected yet. On it: UP1 10.30.0.15, an iperf3 server and an HTTP
  server that answers with the address it sees.
- LAN: a separate VXLAN network per router; the client VM always runs on a different host than its router.
- Configuration of the three foreign appliances only over the serial console (they read no OpenNebula context):
  `benchmarks/routers/tools/vcon.py` drives `virsh console` from a script. Objects: `opennebula/playbooks/stage24_router_lab.yml`.
- Raw results: `UJEP-LAB/benchmarks/routers/results/2026-12-03_router_appliances.txt`.

## Results

| | CHR | OpenWrt | OPNsense | OpenNebula VR |
|---|---|---|---|---|
| DHCP for the LAN from the router | yes | yes | yes | not needed: OpenNebula assigns addresses |
| NAT, upstream sees the router's address | yes | yes | **only after adding a rule** | yes |
| Ping to upstream (avg) | 1.80 ms | 1.07 ms | 1.18 ms | 1.14 ms |
| Throughput, iperf3 4 streams | **0.97 Mbit/s** (licence) | **9.09 Gbit/s** | 1.61 Gbit/s | 8.40 Gbit/s |
| Inbound from the WAN side to the LAN | blocked | blocked | blocked | **forwarded; blocked after the fix below** |
| Failover between two instances | VRRP, manual | keepalived, manual | CARP, manual | **built in, tested: 4.3 s** |
| Configured by OpenNebula (self-service) | no | no | no | **yes** |

Reference without a router (VM to VM across hosts, note 22): 9.04 to 9.17 Gbit/s, so OpenWrt and the OpenNebula VR
cost almost nothing on this fabric. OPNsense (pf, FreeBSD virtio driver, 2 vCPU) reaches about a sixth of it; tuning
(more vCPUs and queues) not tried.

### Findings

1. **The OpenNebula virtual router has no inbound filter.** With `ROUTER4` and `NAT4` enabled it forwards everything.
   UP1, with a route to the LAN through the router, reached the client: the echo request and a TCP SYN were seen on
   the router's LAN port, and the client answered (echo reply, SYN-ACK). UP1 got no answer only because the replies
   left the router un-NATed (the connection started outside) with source 172.20.4.2, and shared_net's anti-spoofing
   filter dropped them at the router's WAN port. On an uplink without that filtering, any host on the uplink
   segment that routes the tenant range through the router reaches the tenant VMs. The three other routers dropped
   the same probes themselves (the probes arrived at their WAN port, none appeared on their LAN port). Fixed on 2026-12-17, see
   "Inbound filter for the OpenNebula router" below.
2. **NAT on OPNsense depends on a gateway.** Automatic outbound NAT only covers interfaces that have a gateway; the
   lab WAN has none. Without an explicit rule, OPNsense forwarded the client's packets with their private source
   address. On shared_net the anti-spoofing filter dropped them, so nothing leaked; on an uplink without filtering
   they would have gone out with tenant addresses. Fixed with one hybrid-mode outbound rule (`opn_nat.sh`).
3. **OpenNebula VR: the floating IP needs real addresses beside it.** With `FLOATING_ONLY=YES` (LAN legs without their
   own address) nobody answered ARP for the gateway address and the client had no connectivity; with an own address
   per instance (as in the older vr1) it works.
4. **Failover of the OpenNebula VR** (two instances on different hosts, keepalived): the active instance was hard
   powered off during a ping every 0.1 s. One gap of 4.3 s, then the floating IP answered from the other instance;
   the first two new HTTP connections after the switch failed, the third worked. When the dead instance came back the
   survivor stayed master, so there was no second outage.
5. **Default credentials.** OPNsense ships with root/`opnsense`, CHR forces a new password at first login, and the
   OpenWrt console gives a root shell with no password. In the test, CHR and OPNsense got random passwords (stored
   only on their hosts); OpenWrt's was not set. In a self-service setting the tenant would get these consoles through
   Sunstone (VNC), so the image must not ship with a known or empty password.
6. **Automation cost.** Everything about the OpenNebula VR is an OpenNebula object. The other three need per-instance
   console work. OPNsense was the hardest: a csh root shell, a FreeBSD login that drops input typed too early, and a
   config file that a plain text edit broke (duplicate `<subnet/>`, WAN left unconfigured). Scripts are passed as
   base64 lines and the config is edited with PHP's XML parser. For tenants to start their own routers, the foreign
   appliances would need a prepared image or a contextualization add-on per tenant network.

## Inbound filter for the OpenNebula router (2026-12-17)

A security group on the router's uplink NIC with **no inbound rules** (outbound all) closes the hole: replies to
connections the LAN started still pass (OpenNebula's groups track connections), nothing new enters. From the upstream
host, with a route to the LAN through the router: ping to the client 0 of 3, TCP to the client refused, ping to the
router's own uplink address 0 of 3, and no packet reached the router's LAN port. Outbound is unchanged (HTTP works,
8.27 Gbit/s). With the filter active the failover test was repeated: 3.9 s outage, and the second instance enforces the
same group. Three lessons on the way:

1. **Security groups on a NIC add up with the network's.** `shared_net` carried the default group 0 (inbound ALL), so a
   restrictive group on the NIC changed nothing (first attempt: only ICMP rule, TCP still forwarded). Group 0 had to be
   taken off the network (OpenNebula documents this); machines created earlier keep their rules. An admin-created uplink
   network is the natural place for this policy; a second network on the same VNI is impossible (both would claim the
   same `ibs1.<vni>` device for different bridges).
2. **A group cannot tell packets for the router from packets forwarded through it.** Allowing ICMP to the router also
   lets pings through to the tenant VMs (confirmed), so the final group allows nothing in. The router is then not
   pingable from the uplink either, which is the usual edge behaviour.
3. **Guest processes do not survive the cluster shutdown.** The VMs are powered off and booted again, so listeners and
   servers started by hand are gone (the upstream's web server had to be restarted); DHCP leases on clients too.

### Can a tenant undo the uplink group? (2026-12-17)

For a router started by a tenant, the policy has to sit on the uplink network, not on the router's NIC. Tried with an
admin-owned uplink network whose forced group has no inbound rules and a tenant (bob) who owns VMs on it:

- A network created with `SECURITY_GROUPS="101"` is stored as `0,101`: OpenNebula appends the default allow-all group
  on creation, so group 0 has to be removed afterwards (the same step as on `shared_net`).
- The forced group needs USE permission for the tenants, otherwise they cannot create any VM on the network.
- **A tenant could reopen the network for its own VM** by adding group 0 to its NIC (`SECURITY_GROUPS="0"`): groups on
  a NIC add up with the network's. Measured in the VM's iptables chain: closed without the attribute, a bare accept
  with it.
- Fix (`stage25`): `NIC/SECURITY_GROUPS` and `NIC_DEFAULT/SECURITY_GROUPS` become restricted attributes in `oned.conf`
  (rolling restart of the three frontends, running VMs untouched). Bob's create with the attribute and `nic-attach` with
  it are now refused, the plain VM is created. Tenants set security groups per network, as in isolation test 4.

## Two LANs of one tenant behind one router (2026-12-17)

OpenWrt router with a second network hot-attached to the running VM (`onevm nic-attach`), its own zone with
`forward REJECT`, DHCP, and a client in each LAN (both reach the upstream, and each other's listeners on 8080 and
9090 exist).

| | ping | tcp 8080 | tcp 9090 |
|---|---|---|---|
| default, no forwarding between the zones | A to B 0/2, B to A 0/2 | blocked both ways | blocked both ways |
| one rule: `lan` to `lan2` tcp 8080 | blocked | **A to B reaches**, B to A blocked | blocked both ways |

So a tenant can have several networks behind one router and the router's firewall decides precisely what crosses; a
rule opens only what it names and only in the stated direction. This is the segmentation the assignment asks for, done
with an ordinary zone firewall on top of the VXLAN isolation.

## OPNsense throughput

Switching off checksum, segmentation and receive offload on both virtio interfaces did not change anything (1.53 against
1.61 Gbit/s), so the limit is FreeBSD's single-queue virtio path with 2 vCPUs, not offload. More vCPUs and multiqueue
were not tried.

## Assessment for the thesis

- **Self-service edge per tenant network:** the OpenNebula virtual router is the only candidate a tenant can start
  without an administrator. It is fast (8.3 Gbit/s) and fails over automatically (3.9 to 4.3 s); with the uplink
  security group it also has a closed inbound side.
- **Full firewall as a managed service** (central or per-faculty edge run by administrators): OpenWrt combines near
  line-rate throughput, a safe default (WAN deny, LAN-to-WAN masquerade) and scriptable configuration (`uci`).
  OPNsense offers the richest firewall and GUI but was slow here and needs care with NAT. CHR is unusable for
  throughput without a paid licence.

## Not tested

Redundancy for CHR, OpenWrt and OPNsense; their GUIs/APIs as an automation path; IPv6; OPNsense tuning (vCPUs,
multiqueue); the security group as a tenant-visible or admin-forced setting (set on the router object by an
administrator; the tenant-side bypass is closed, see above). The real uplink: the owner still has to supply
the VM address range, gateway and DHCP information.
