# VLANs, Router-on-a-Stick, DHCP Relay & Inter-VLAN ACL

**CCNA 200-301 Domains:** 2.0 Network Access (2.1 VLANs, 2.2 trunking) · 3.0 IP Connectivity (inter-VLAN routing) · 4.0 IP Services (4.6 DHCP relay) · 5.0 Security (5.6 ACLs)
**Tool:** Cisco Packet Tracer · **Completed:** August 16, 2026

## Objective

Build a two-switch, multi-VLAN network where:

1. **VLAN 10** and **VLAN 20** span both switches over 802.1Q trunks
2. One router provides a gateway for every VLAN using **Router-on-a-Stick** (ROAS) subinterfaces
3. A single central **DHCP server** in VLAN 1 serves both client VLANs through **DHCP relay** (`ip helper-address`)
4. **ACLs** stop VLAN 10 and VLAN 20 from talking to each other. The final `permit ip any any` lets everything else through, which is why both VLANs still get addresses from the DHCP server via ROAS

## Topology

![Topology](topology.png)

| Device | Role | Connection |
| --- | --- | --- |
| r1 (2901, labelled Router0) | ROAS gateway, DHCP relay, ACLs | G0/0 trunk → sw0 Fa0/1 |
| sw0 (2960, labelled Switch0) | Access switch | Fa0/1 trunk to r1, Fa0/6 trunk to sw1 |
| sw1 (2960, labelled Switch1) | Access switch | Fa0/1 trunk to sw0 |
| DHCP server (Server-PT) | Central DHCP, **10.0.0.2/24**, gateway 10.0.0.1 | sw0, VLAN 1 |

| VLAN | Subnet | Gateway (r1 subinterface) | Hosts |
| --- | --- | --- | --- |
| 1 (native) | 10.0.0.0/24 | G0/0.1 → 10.0.0.1 | DHCP server |
| 10 | 10.0.10.0/24 | G0/0.10 → 10.0.10.1 | sw0: Printer0, PC0–PC2 (Fa0/2–5) · sw1: Printer1, PC3–PC5 (Fa0/2–5) |
| 20 | 10.0.20.0/24 | G0/0.20 → 10.0.20.1 | sw0: PC6–PC8 (Fa0/8–10) · sw1: PC9–PC11 (Fa0/6–8) |

## Configuration

### Switches: trunks and access ports

```
sw0:
interface fastEthernet 0/1          ! to r1
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20
interface fastEthernet 0/6          ! to sw1
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20
interface range fastEthernet 0/2 - 5
 switchport mode access
 switchport access vlan 10
interface range fastEthernet 0/8 - 10
 switchport mode access
 switchport access vlan 20

sw1:
interface fastEthernet 0/1          ! to sw0
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20
interface range fastEthernet 0/2 - 5
 switchport mode access
 switchport access vlan 10
interface range fastEthernet 0/6 - 8
 switchport mode access
 switchport access vlan 20
```

The trunks carry tagged frames for VLANs 10 and 20, and untagged frames for **native VLAN 1** (the default, so it doesn't appear in `show run`). `switchport trunk allowed vlan` limits each trunk to the VLANs actually in use.

### Router-on-a-Stick with DHCP relay

```
interface GigabitEthernet0/0
 no ip address
 no shutdown
interface GigabitEthernet0/0.1
 encapsulation dot1Q 1 native
 ip address 10.0.0.1 255.255.255.0
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.0.10.1 255.255.255.0
 ip helper-address 10.0.0.2
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.0.20.1 255.255.255.0
 ip helper-address 10.0.0.2
```

- The physical G0/0 has **no IP address**; it is just the trunk. Each **subinterface** is the gateway for one VLAN.
- `encapsulation dot1Q <vlan>` ties a subinterface to a VLAN tag. `native` on G0/0.1 matches the switches' untagged native VLAN.
- **`ip helper-address 10.0.0.2`**: a DHCP DISCOVER is a broadcast and stops at the router. The helper turns it into a unicast to the server and fills in the **giaddr** (gateway address) field with the subinterface's IP (10.0.10.1 or 10.0.20.1). The server uses giaddr to pick the pool for that subnet.

### DHCP server pools

![DHCP server address](dhcp-server-ip.png)

![DHCP pools](dhcp-pools.png)

| Pool | Default gateway | Start address | Serves |
| --- | --- | --- | --- |
| Pool vlan10 | 10.0.10.1 | 10.0.10.11 | VLAN 10 (relay giaddr 10.0.10.1) |
| serverPool vlan 20 | 10.0.20.1 | 10.0.20.11 | VLAN 20 (relay giaddr 10.0.20.1) |
| serverPool | 10.0.0.1 | 10.0.0.11 | VLAN 1 |

The pool list screenshot shows the original start addresses, before the fix described under Review Notes.

### ACLs: block VLAN 10 ↔ VLAN 20

```
ip access-list extended block10-20
 permit udp 10.0.10.0 0.0.0.255 any eq bootps
 permit udp 10.0.10.0 0.0.0.255 any eq bootpc
 deny ip 10.0.10.0 0.0.0.255 10.0.20.0 0.0.0.255
 permit ip any any
ip access-list extended block20-10
 permit udp 10.0.20.0 0.0.0.255 any eq bootps
 permit udp 10.0.20.0 0.0.0.255 any eq bootpc
 deny ip 10.0.20.0 0.0.0.255 10.0.10.0 0.0.0.255
 permit ip any any

interface GigabitEthernet0/0.10
 ip access-group block10-20 in
interface GigabitEthernet0/0.20
 ip access-group block20-10 in
```

Each ACL is applied **inbound on its VLAN's own subinterface**, the first point where that VLAN's traffic enters the router, following the extended-ACL rule of filtering close to the source. `bootps` = UDP 67 (server), `bootpc` = UDP 68 (client).

## Verification

| Test | Expected | Result |
| --- | --- | --- |
| VLAN 10 PC requests DHCP | gets 10.0.10.x via relay | ✅ Pass |
| VLAN 20 PC requests DHCP | gets 10.0.20.x via relay | ✅ Pass |
| VLAN 10 → VLAN 10 across switches | success (same VLAN, over trunk) | ✅ Pass |
| VLAN 10 → VLAN 20, **before** ACL | success (routed by r1) | ✅ Pass, **TTL=127** |
| VLAN 10 → VLAN 20, **after** ACL | blocked | ✅ Unreachable |

**TTL=127** proves the inter-VLAN ping crossed exactly one router: Windows-style hosts send with TTL 128, and r1 subtracted 1 while routing between the subnets.

Useful commands: `show vlan brief`, `show interfaces trunk` (switches), `show ip interface brief`, `show access-lists` (router).

## Review Notes

**1. The DHCP permit lines are not what keeps DHCP working.** The ACL comments assumed the `permit udp … bootps/bootpc` lines protect DHCP from the deny. In practice:

- A client's DISCOVER and first REQUEST have source **0.0.0.0** and destination **255.255.255.255**, so they don't match `10.0.10.0 0.0.0.255` as a source. They pass on the final `permit ip any any`.
- Renewals go from the client to the **DHCP server (10.0.0.2)**, not to VLAN 20, so the deny line never matches them either.
- The `eq bootpc` line matches destination port 68, but traffic *from* clients goes *to* port 67.

The lab works, because DHCP traffic never hits the deny line. The first two lines of each ACL can be removed without changing the result. The real lesson is the one the ACL gets right: **specific denies, then `permit ip any any`** so the implicit deny doesn't block everything else.

**2. DHCP pools started at the gateway address (fixed).** Originally `Pool vlan10` started at **10.0.10.1** and `serverPool vlan 20` at **10.0.20.1**, the same addresses as r1's subinterfaces, and `serverPool` started at the network address **10.0.0.0**. All three pools now start at **.11**, leaving .1–.10 in each subnet for the gateway, the server and statically addressed devices such as the printers.

**3. Native VLAN 1 carries the server.** It works, but best practice keeps VLAN 1 unused and puts servers in their own VLAN (for example VLAN 99, with a G0/0.99 subinterface), and sets the trunk native VLAN to an unused ID to prevent VLAN-hopping.

**4. Small tip:** typing an unknown command at `r1#` (here `cond`) makes IOS try to resolve it as a hostname and hang for a few seconds. `no ip domain-lookup` stops that.

## Key Takeaways

- ROAS = one physical link, one subinterface per VLAN, one gateway per subnet.
- `ip helper-address` lets one DHCP server serve many VLANs. The server chooses the pool from the relay's giaddr.
- Inter-VLAN routing is open by default. ACLs on the subinterfaces decide which VLANs may talk.
- Always end a deny-based ACL with `permit ip any any`, and check which addresses your permits actually match.
