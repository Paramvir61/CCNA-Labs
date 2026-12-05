# STP Port Election, PortFast & BPDU Guard

**CCNA 200-301 Domain:** 2.0 Network Access (2.5 Interpret basic operations of Rapid PVST+ Spanning Tree Protocol: root port, root bridge, other port names, port states and roles, PortFast, BPDU guard)
**Tool:** Cisco Packet Tracer · **Completed:** September 2, 2026

## Objective

Work out by hand how Spanning Tree Protocol elects the root bridge, root ports and designated ports in a looped four-switch topology, predict which ports block, and confirm it with `show spanning-tree`. Then protect an access port with **PortFast** and **BPDU guard**.

## Topology

![Topology](topology.png)

| Link | Ports | Result |
| --- | --- | --- |
| SW1 ↔ SW2 | SW1 Fa0/1 ↔ SW2 Fa0/1 | forwarding |
| SW1 ↔ SW3 | SW1 Fa0/2 ↔ SW3 Fa0/2 | forwarding |
| SW2 ↔ SW3 | SW2 Fa0/3 ↔ SW3 Fa0/3 | **SW2 Fa0/3 blocked** |
| SW2 ↔ SW4 | SW2 Fa0/2 ↔ SW4 Fa0/1 | **SW4 Fa0/1 blocked** |
| SW3 ↔ SW4 | SW3 Fa0/1 ↔ SW4 Fa0/2 | forwarding |
| SW4 → PC0 | SW4 Fa0/3 | PortFast + BPDU guard |

Five links between four switches form two loops. Without STP, broadcasts would circle forever (a **broadcast storm**) and MAC tables would keep flapping. STP breaks the loops by blocking exactly two ports, the orange link lights in the diagram.

## Why We Need STP

Redundant links protect against a single cable or switch failure, but Ethernet frames have no TTL, so a loop lets a single broadcast circulate and multiply until the network collapses. STP keeps the redundant links in a **blocking** state and only unblocks them if an active path fails.

## The Election, Step by Step

All four switches use the default priority of **32768**, plus the VLAN number as the *extended system ID*, which gives the `32769` in the output for VLAN 1. With equal priorities, MAC address decides every tie.

| Switch | MAC address | Bridge ID rank |
| --- | --- | --- |
| SW1 | 0001.4372.86AA | 1 (lowest) |
| SW3 | 0001.64C6.B7BA | 2 |
| SW4 | 000A.41B9.91A7 | 3 |
| SW2 | 00E0.B0B6.3943 | 4 (highest) |

### 1. Root bridge: lowest Bridge ID

**SW1** has the lowest MAC and becomes the root bridge. **Every port on the root bridge is a designated port**, so SW1 Fa0/1 and Fa0/2 forward.

### 2. Root ports: each non-root switch's best path to the root

Each FastEthernet link costs **19**.

| Switch | Paths to root | Root port | Why |
| --- | --- | --- | --- |
| SW2 | direct (19) | **Fa0/1** | lowest cost |
| SW3 | direct (19) | **Fa0/2** | lowest cost |
| SW4 | via SW2 (38) or via SW3 (38) | **Fa0/2** (toward SW3) | equal cost, so the tie goes to the neighbor with the **lowest Bridge ID**: SW3 beats SW2 |

The tie-breakers, in order: lowest **root path cost** → lowest **neighbor (sender) Bridge ID** → lowest **neighbor port ID**.

### 3. Designated ports: one per link, the side closer to the root

| Link | Root cost of each side | Designated port | Other side |
| --- | --- | --- | --- |
| SW1 ↔ SW2 | 0 vs 19 | SW1 Fa0/1 (root bridge) | SW2 Fa0/1 = root port |
| SW1 ↔ SW3 | 0 vs 19 | SW1 Fa0/2 (root bridge) | SW3 Fa0/2 = root port |
| SW2 ↔ SW3 | 19 vs 19, a tie | **SW3 Fa0/3** (lower Bridge ID) | **SW2 Fa0/3 = blocked** |
| SW2 ↔ SW4 | 19 vs 38 | **SW2 Fa0/2** | **SW4 Fa0/1 = blocked** |
| SW3 ↔ SW4 | 19 vs 38 | **SW3 Fa0/1** | SW4 Fa0/2 = root port |

### 4. Everything else blocks

Any port that is neither a root port nor a designated port goes to **blocking**: SW2 Fa0/3 and SW4 Fa0/1. Both blocked ports sit on the switches with the highest Bridge IDs.

## Verification

`show spanning-tree` on each switch matches the hand calculation exactly.

**SW1 (root bridge)**

```
  Root ID    Priority    32769
             Address     0001.4372.86AA
             This bridge is the root

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/2            Desg FWD 19        128.2    P2p
```

**SW2**

```
  Root ID    Priority    32769
             Address     0001.4372.86AA
             Cost        19
             Port        1(FastEthernet0/1)
  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     00E0.B0B6.3943

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/3            Altn BLK 19        128.3    P2p
Fa0/1            Root FWD 19        128.1    P2p
```

**SW3**

```
  Root ID    Priority    32769
             Address     0001.4372.86AA
             Cost        19
             Port        2(FastEthernet0/2)
  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0001.64C6.B7BA

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/2            Root FWD 19        128.2    P2p
Fa0/3            Desg FWD 19        128.3    P2p
```

**SW4**

```
  Root ID    Priority    32769
             Address     0001.4372.86AA
             Cost        38
             Port        2(FastEthernet0/2)
  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     000A.41B9.91A7

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/3            Desg FWD 19        128.3    P2p
Fa0/2            Root FWD 19        128.2    P2p
Fa0/1            Altn BLK 19        128.1    P2p
```

Fa0/3 is the edge port to PC0. With PortFast it forwards straight away as a designated port, and BPDU guard shuts it down if a switch ever appears there.

| Output field | Meaning |
| --- | --- |
| `This bridge is the root` | SW1 won the election |
| `Cost 19` / `Cost 38` | total path cost to the root: one or two FastEthernet hops |
| `Root` / `Desg` / `Altn` | root port / designated port / alternate (a blocked backup path to the root) |
| `FWD` / `BLK` | forwarding / blocking |
| `128.1` | port priority (default 128) . port number, the last tie-breaker |
| Hello 2 s, Max Age 20 s, Forward Delay 15 s | the 802.1D timers |

## Choosing the Root Bridge on Purpose

With default priorities, the switch with the **lowest MAC** becomes root, usually the oldest hardware, wherever it happens to sit. Because the root decides which links forward and which block, a random root can push traffic over longer paths and makes it hard to predict which links are idle.

Set the root deliberately with a lower priority, in steps of **4096**:

```
spanning-tree vlan 1 priority 4096
```

or let IOS pick a value lower than the current root:

```
spanning-tree vlan 1 root primary
spanning-tree vlan 1 root secondary     ! on the backup root
```

## PortFast and BPDU Guard

A normal STP port takes about **30 seconds** to forward: 15 s listening plus 15 s learning. That is too slow for a PC booting up and asking for a DHCP address.

**PortFast** sends an access port straight to forwarding. It is only safe on ports that connect to **end devices**, never to another switch.

**BPDU guard** protects a PortFast port: if a BPDU arrives (meaning a switch has been plugged in), the port goes to **err-disabled** at once, before a loop can form.

### Configuration on SW4 Fa0/3

From `show running-config` on SW4:

```
spanning-tree mode pvst
!
interface FastEthernet0/3
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
```

- `spanning-tree mode pvst`: Per-VLAN Spanning Tree, a separate STP instance for each VLAN (`rapid-pvst` would converge faster).
- `switchport mode access`: PortFast only takes effect on non-trunking ports. Fa0/3 first ran in the default dynamic mode, which worked because PC0 can't form a trunk; setting access mode explicitly is best practice for edge ports.

### Test

- **PC0 connected:** the port goes straight to forwarding, with no 30-second wait.
- **Switch5 connected:** Switch5 sends BPDUs, BPDU guard triggers, and Fa0/3 goes to **err-disabled**, so the link goes down.

| Port setup | A switch is plugged in |
| --- | --- |
| PortFast only | The port loses PortFast and joins normal STP. It stays up and may block if it creates a loop. |
| PortFast + BPDU guard | The port goes **err-disabled** immediately. It needs `shutdown` / `no shutdown` (or `errdisable recovery`) after the switch is removed. |

## Key Takeaways

- Election order: **root bridge → root ports → designated ports → everything else blocks**.
- Tie-breakers: lowest cost → lowest neighbor Bridge ID → lowest neighbor port ID.
- All ports on the root bridge are designated. A port's **role** (root, designated, alternate) decides its **state** (forwarding or blocking).
- Set the root bridge with `priority` or `root primary` instead of leaving it to MAC addresses.
- Use PortFast on edge ports only, and always pair it with BPDU guard.
