# Port Security

**CCNA 200-301 Domain:** 5.0 Security Fundamentals (5.7 Configure and verify Layer 2 security features: DHCP snooping, dynamic ARP inspection, and port security)
**Tool:** Cisco Packet Tracer · **Completed:** August 21, 2026

## Objective

Lock each access port on a switch to the one device that's supposed to be there. Each port learns its device's MAC address automatically (**sticky**). If a different device is plugged in and sends traffic, the switch shuts the port down.

## Topology

![Topology](topology.png)

| Device | IP address | Switch port |
| --- | --- | --- |
| Router0 (2901) G0/0 | 10.0.0.1/24 | Fa0/1 (no port security) |
| PC0 | 10.0.0.3/24 | Fa0/2 |
| PC1 | 10.0.0.4/24 | Fa0/3 |
| PC2 | 10.0.0.5/24 | Fa0/4 (the original device) |
| PC3 | 10.0.0.6/24 | moved onto Fa0/4 to test a violation |

All hosts use static IPs on 10.0.0.0/24.

## Why Port Security

An access port normally accepts any device plugged into it. Port security limits **how many** MAC addresses a port accepts, and optionally **which** ones. That protects against:

- **Unauthorized devices** plugged into a wall port (a personal laptop, a rogue switch or access point)
- **MAC flooding attacks**, where an attacker sends frames from thousands of fake MACs to fill the switch's MAC table, so the switch floods traffic out of every port where the attacker can capture it

## Configuration

```
Switch(config)# interface range fastEthernet 0/2 - 4
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport port-security
Switch(config-if-range)# switchport port-security maximum 1
Switch(config-if-range)# switchport port-security mac-address sticky
Switch(config-if-range)# switchport port-security violation shutdown
```

| Command | Purpose |
| --- | --- |
| `switchport mode access` | port security only works on static access (or trunk) ports, not on dynamic `auto` ports |
| `switchport port-security` | turn the feature on for these ports |
| `maximum 1` | one MAC address per port (the default) |
| `mac-address sticky` | learn the first MAC seen and write it into the running config |
| `violation shutdown` | on a violation, put the port into **err-disabled** (the default) |

### What `show running-config` shows

```
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 0002.4A07.DC55
!
interface FastEthernet0/3
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 00D0.D3B1.9A37
!
interface FastEthernet0/4
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 0002.1780.42B8
```

- `maximum 1` and `violation shutdown` were entered but **don't appear**: they're the default values, and IOS hides defaults in `show run`.
- Each port has learned one **sticky MAC**: the MAC of the PC plugged in when port security was enabled. That line is now part of the config, as if it had been typed manually.
- Sticky MACs live in the **running** config. Run `copy running-config startup-config` (or `write`) to keep them after a reload, or the ports learn again from scratch.

## Violation Modes

| Mode | Drops traffic | Log / SNMP trap | Violation counter | Port |
| --- | --- | --- | --- | --- |
| **protect** | ✅ | ❌ | ❌ | stays up |
| **restrict** | ✅ | ✅ | ✅ increments | stays up |
| **shutdown** (default) | ✅ | ✅ | ✅ increments | **err-disabled** (link down) |

- **Protect** is the "quiet" mode: the only sign of a violation is missing traffic and a full MAC count in `show port-security interface`.
- **Restrict** logs the violation but keeps the port working for the allowed device: visibility without an outage.
- **Shutdown** takes the whole port down, for the allowed device too, until an administrator brings it back.

### Recovering an err-disabled port

Manually:

```
Switch(config)# interface fastEthernet 0/4
Switch(config-if)# shutdown
Switch(config-if)# no shutdown
```

Or automatically, after a timer:

```
Switch(config)# errdisable recovery cause psecure-violation
Switch(config)# errdisable recovery interval 300
```

Remove the unauthorized device first, or the port goes straight back into err-disabled.

## Verification

### The violation test

PC2's cable was moved off Fa0/4 and plugged into PC3. Fa0/4 had already learned PC2's MAC (0002.1780.42B8) as its one sticky address, so PC3's MAC is a second address, which is over the maximum of 1.

**A violation is triggered by traffic, not by plugging in.** When PC3 is first connected, the link comes up normally. As soon as PC3 sends a frame, the switch sees an unknown MAC on Fa0/4 and puts the port into **err-disabled**.

PC3 pinged the router, and every request failed:

![PC3 ping fails](pc3-ping.png)

The switch logged the violation, naming PC3's MAC address:

```
%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/4, changed state to down
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/4, putting Fa0/4 in err-disable state.
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0060.5CD7.CBB8 on port FastEthernet0/4.
```

- **0060.5CD7.CBB8** is PC3, not the sticky MAC 0002.1780.42B8 (PC2), so it was a second address on a port allowed only one.
- `PSECURE_VIOLATION` is severity **2 (critical)**; `ERR_DISABLE` is severity **4 (warning)**.

The link to PC3 turned **red** on both ends:

![Fa0/4 err-disabled](violation.png)

### Recovery

PC2 was plugged back into Fa0/4, and the port was recovered manually with `shutdown` then `no shutdown`:

```
Switch(config)# interface f0/4
Switch(config-if)# shutdown
%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to administratively down
Switch(config-if)# no shutdown
%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/4, changed state to up
```

After recovery, the port is secure again with PC2 as its one allowed device:

```
Switch# show port-security interface f0/4
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 0002.1780.42B8:1
Security Violation Count   : 0
```

- **Secure-up**: the port is forwarding again.
- **Sticky MAC Addresses: 1**: PC2's learned address is still the only one allowed.
- **Last Source Address 0002.1780.42B8:1**: the latest frame on the port came from PC2's sticky MAC, in VLAN 1. The authorized device is back and passing traffic.

### Commands

- `show port-security`: each secured port with its maximum, current MAC count, violation count and mode
- `show port-security interface fa0/4`: port status (`Secure-up` or `Secure-shutdown`), last source MAC, violation count
- `show port-security address`: every secure MAC and its type (`SecureSticky`)
- `show interfaces status`: an err-disabled port shows as **err-disabled**

## Key Takeaways

- Port security is configured per access port and limits which MAC addresses can use it.
- **Sticky** learning gives you a per-port allow-list without typing MACs by hand. Save the config to keep it.
- **Shutdown** is the default violation mode and needs manual (or timed) recovery. **Restrict** is often a better fit where an outage would hurt more than the risk.
- Uplinks to routers or other switches (Fa0/1 here) are normally left without port security, because many MACs legitimately arrive on them.
