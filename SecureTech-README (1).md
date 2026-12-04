# SecureTech Solutions — Secure Multi-Site Enterprise Network

![Cisco Packet Tracer](https://img.shields.io/badge/Simulation-Cisco%20Packet%20Tracer-1D70B7)
![Routing](https://img.shields.io/badge/Routing-OSPF%20Area%200-198754)
![Security](https://img.shields.io/badge/Security-Extended%20ACLs-DB693A)
![Status](https://img.shields.io/badge/Status-Lab%20Validated-555555)

> **Enterprise network design, multi-site routing, centralized network services, and guest access control — implemented and tested in Cisco Packet Tracer.**

**Project type:** Academic / hands-on network simulation  
**Year:** 2026  
**Locations modeled:** Tunis (HQ), Sfax (Branch 1), Le Kef (Branch 2), Tunisia  
**Focus:** Network Engineering, Routing & Switching, Network Security

> **Scope note:** This is a *simulated* environment. The ISP, public-facing addresses, servers, resilience scenarios, and security controls are modeled inside Packet Tracer; this is not a production deployment or a real public-Internet connection.

## 1. Project overview

SecureTech Solutions simulates the network of an organization with a headquarters and two branch offices. The goal is to connect users across sites while segmenting departments, providing shared infrastructure services, implementing resilient WAN routing, and restricting guest access to sensitive internal networks.

### Objectives

- Connect three enterprise sites over a redundant triangular WAN.
- Isolate departments using VLANs and IEEE 802.1Q trunks.
- Enable inter-VLAN routing using Router-on-a-Stick.
- Exchange routes dynamically via OSPF Area 0 and validate failover.
- Serve addressing and name-resolution centrally with DHCP, DHCP Relay, and DNS.
- Host an internal HTTP intranet.
- Provide access to a simulated external HTTP server via NAT/PAT overload.
- Restrict guest VLANs with extended ACLs while allowing essential services.
- Validate connectivity, routing, and security with Cisco IOS commands and client tests.

## 2. Network architecture

```text
                          +-------------------+
                          | R1-HQ — Tunis     |
                          | OSPF RID 1.1.1.1  |
                          +-------------------+
                            /               \
                           /    OSPF Area 0  \
                          /                   \
             +-------------------+     +-------------------+
             | R2 — Sfax         |-----| R3 — Le Kef       |
             | RID 2.2.2.2       |     | RID 3.3.3.3       |
             +-------------------+     +-------------------+
                      |                        |
                Branch switch              Branch switch

    HQ LAN: R1 — SW-HQ-CORE — SW-HQ-ACCESS1 / SW-HQ-ACCESS2
                   |
             Server VLAN 50
             DHCP/DNS + Intranet

    External access (simulated): R1 — R4-EDGE [PAT] — R5-ISP — SRV-INTERNET
```

**Core equipment:** three enterprise routers (R1–R3), five LAN switches, a dedicated edge router (R4), an ISP simulator (R5), client PCs, and centralized/internal/external servers.

### WAN point-to-point addressing

| Link | Subnet | Endpoint 1 | Endpoint 2 |
|---|---|---|---|
| R1–R2 | `10.255.0.0/30` | R1 `10.255.0.1` | R2 `10.255.0.2` |
| R1–R3 | `10.255.0.4/30` | R1 `10.255.0.5` | R3 `10.255.0.6` |
| R2–R3 | `10.255.0.8/30` | R2 `10.255.0.9` | R3 `10.255.0.10` |

### Site addressing convention

| Site | Example subnet | Example gateway |
|---|---|---|
| Tunis (HQ) | `10.10.X.0/24` | `10.10.X.1` |
| Sfax | `10.20.X.0/24` | `10.20.X.1` |
| Le Kef | `10.30.X.0/24` | `10.30.X.1` |

`X` represents the VLAN number; actual instantiated VLANs depend on site requirements.

## 3. VLAN design and inter-VLAN routing

| VLAN | Name | Purpose |
|---|---|---|
| 10 | ADMIN | Administration |
| 20 | RH | Human Resources |
| 30 | FINANCE | Finance |
| 40 | IT | IT operations |
| 50 | SERVERS | Centralized services |
| 60 | GUEST | Guest clients |
| 99 | MGMT | Device management |
| 999 | NATIVE | Trunk native VLAN |

Access switches attach end devices to appropriate VLANs. Trunks carry the required VLANs between switches and from the HQ core switch to R1. A separate native VLAN (`999`) is used on the trunk links.

**Representative Cisco IOS commands** (illustrations, not a full exported running configuration):

```cisco
vlan 10
 name ADMIN
vlan 60
 name GUEST

interface FastEthernet0/24
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,60,99,999

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0
```

Each router uses 802.1Q subinterfaces to act as the default gateway for local VLANs. VLAN access and routing are separate concepts: VLANs provide layer-2 segmentation, while routed traffic is controlled by layer-3 policies such as ACLs.

## 4. OSPF Area 0 and WAN resiliency

The three internal routers participate in **OSPF process 1, Area 0**, with router IDs `1.1.1.1`, `2.2.2.2`, and `3.3.3.3`. LAN subnets are advertised, and LAN-facing OSPF interfaces can be set passive to avoid forming adjacencies with client devices.

```cisco
router ospf 1
 router-id 1.1.1.1
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.4 0.0.0.3 area 0
 network 10.10.10.0 0.0.0.255 area 0
```

**Failover validation:** A WAN interface was administratively shut down to emulate a failed link. Neighbor status and routing tables were checked to verify that an alternative WAN path was available and that OSPF reconverged. OSPF routing redundancy does **not** eliminate every single point of failure in the architecture.

Useful checks:

```cisco
show ip ospf neighbor
show ip route ospf
show ip protocols
show ip ospf interface brief
```

## 5. Centralized network services

| Component | Address / setting | Role |
|---|---|---|
| DHCP + DNS server | `10.10.50.10` | 11 DHCP pools and internal DNS |
| Intranet HTTP server | `10.10.50.20` | Internal web application demo |
| Intranet DNS record | `intranet.securetech.test` | A record pointing to `10.10.50.20` |

**DHCP Relay** allows client VLANs on all three sites to obtain addresses from the centralized server at the HQ:

```cisco
interface GigabitEthernet0/0.10
 ip helper-address 10.10.50.10
```

Client validation included address assignment, correct gateways/DNS information, internal name resolution, and HTTP access from authorized users.

## 6. Simulated Internet edge and NAT/PAT

The simulated edge includes:

- **R4-EDGE:** internal/transit side `10.10.100.2`; external side `203.0.113.2`.
- **R5-ISP:** `203.0.113.1` toward R4; `198.51.100.1` toward the external server.
- **SRV-INTERNET:** `198.51.100.10` running HTTP.

> The `203.0.113.0/24` and `198.51.100.0/24` ranges are reserved for documentation and are used here only in the simulation.

PAT overload translates multiple internal client sessions to a shared simulated external IPv4 address. The HQ router has a default route toward the edge and advertises a default route through OSPF to participating branches.

**Representative commands:**

```cisco
access-list 10 permit 10.0.0.0 0.255.255.255
ip nat inside source list 10 interface GigabitEthernet0/1 overload

! On R1, assuming R4 is reachable via the transit subnet:
ip route 0.0.0.0 0.0.0.0 10.10.100.2
router ospf 1
 default-information originate
```

The actual device configuration must also designate its inside/outside NAT interfaces and provide the necessary return routes.

Validated translated clients included `10.10.10.100` (HQ), `10.20.10.100` (Sfax), and `10.30.10.101` (Le Kef). Verification used `show ip nat translations` and simulated ICMP/HTTP access to `198.51.100.10`.

## 7. Guest security using extended ACLs

An extended ACL was applied **inbound** on each site's guest subinterface:

| Site | ACL | Interface |
|---|---|---|
| Tunis | `GUEST_HQ_FILTER` | R1 `G0/0.60` |
| Sfax | `GUEST_SFAX_FILTER` | R2 `G0/0.60` |
| Le Kef | `GUEST_KEF_FILTER` | R3 `G0/0.60` |

**Policy intent:**

1. Permit necessary DHCP requests and DNS queries to the central server.
2. Deny other guest traffic to internal private networks in `10.0.0.0/8`.
3. Permit remaining traffic toward the simulated external network.

ACL rule order matters because Cisco IOS processes entries top-to-bottom and applies an implicit deny if no rule matches.

**Illustrative simplified policy** — not the exact complete ACL exported from the `.pkt` file:

```cisco
ip access-list extended GUEST_SFAX_FILTER
 permit udp any eq bootpc any eq bootps
 permit udp 10.20.60.0 0.0.0.255 host 10.10.50.10 eq domain
 permit tcp 10.20.60.0 0.0.0.255 host 10.10.50.10 eq domain
 deny ip 10.20.60.0 0.0.0.255 10.0.0.0 0.255.255.255
 permit ip 10.20.60.0 0.0.0.255 any
!
interface GigabitEthernet0/0.60
 ip access-group GUEST_SFAX_FILTER in
```

The validation included both **positive tests** (DHCP/DNS and external HTTP allowed) and **negative tests** (access to internal administrative networks and intranet denied). DNS could be permitted even when ICMP to the DNS server was blocked.

## 8. Test and validation matrix

| Test case | Method | Observed outcome |
|---|---|---|
| VLAN segmentation | `show vlan brief`, access-port checks | VLAN assignments validated |
| 802.1Q trunking | `show interfaces trunk` | Trunks/native/allowed VLANs validated |
| Local inter-VLAN communication | ICMP via subinterface gateways | Passed for authorized networks |
| OSPF neighbors | `show ip ospf neighbor` | Full adjacency observed |
| OSPF routes | `show ip route ospf` | Branch routes learned |
| WAN failover | Simulated interface shutdown | Alternative routing path verified |
| Cross-site DHCP | Client DHCP + IP settings | Address assignment via relay validated |
| Internal DNS | Resolve `intranet.securetech.test` | Correct intranet address returned |
| Intranet HTTP | Browser on authorized PC | Internal webpage accessible |
| NAT/PAT | `show ip nat translations` | Translations for all three sites observed |
| Simulated external access | ICMP + HTTP to `198.51.100.10` | Successful tests |
| Guest network restrictions | ICMP/HTTP and `show access-lists` | Internal access blocked; allowed services preserved |

These outcomes summarize the project tests; include screenshots or Packet Tracer artifacts for reproducible evidence.

## 9. Suggested repository structure

```text
SecureTech-Solutions/
├── README.md
├── packet-tracer/
│   └── SecureTech-Solutions.pkt     # Add the actual final .pkt file
├── screenshots/
│   ├── 01-topology.png
│   ├── 02-vlans-trunks.png
│   ├── 03-ospf-neighbors.png
│   ├── 04-dhcp-dns.png
│   ├── 05-nat-pat.png
│   └── 06-guest-acl.png
└── demo/
    └── securetech-demo.mp4          # Optional: only if within GitHub file limits
```

**Add your actual artifacts** to these folders. The filenames shown are suggestions; the screenshots and `.pkt` file are not bundled with this README.

### Recommended evidence screenshots

1. Final three-site Packet Tracer topology.
2. `show vlan brief` / `show interfaces trunk`.
3. `show ip ospf neighbor` and `show ip route ospf`.
4. DHCP assignment and DNS/intranet verification.
5. `show ip nat translations` after client traffic.
6. `show access-lists` and allowed/blocked guest tests.

## 10. How to reproduce

1. Install a compatible **Cisco Packet Tracer** version.
2. Download the actual final `.pkt` file from `packet-tracer/` once uploaded.
3. Open it in Packet Tracer and allow simulation convergence.
4. Check interface status, VLAN trunking, OSPF neighbors, and routes.
5. Set clients to DHCP where required and verify their IP configurations.
6. Test internal DNS and intranet HTTP from authorized VLANs.
7. Generate traffic to the simulated external server and inspect NAT/PAT translations.
8. Test guest VLAN access: verify both permitted services and denied private destinations.
9. Optionally disable a WAN link to inspect OSPF reconvergence; restore it after testing.

## 11. Engineering decisions and limitations

**Decisions:** VLAN separation by department; consistent per-site IPv4 addressing; OSPF for dynamic routing with WAN alternatives; centralized DHCP/DNS; edge PAT; extended ACLs for guest control.

**Known limitations:**

- Packet Tracer is a learning simulator, not a full replacement for production Cisco platforms.
- Shared services and the edge router can remain single points of failure.
- VLANs and router ACLs alone do not constitute a complete enterprise security architecture.
- The simulated ISP and documentation-range addresses are not evidence of real Internet access.
- The supplied command excerpts document the design but are not full router/switch configuration backups.

### Potential improvements

- Secure device management with SSH and AAA.
- Layer-2 hardening (DHCP Snooping, Dynamic ARP Inspection, port security).
- Network monitoring, Syslog, and SNMP.
- More comprehensive firewall and IDS/IPS policies.
- SIEM integration and centralized detection use cases.
- Redundant edge devices and service availability improvements.

## 12. Skills demonstrated

`Cisco IOS` · `Cisco Packet Tracer` · `Enterprise Network Design` · `IPv4 Subnetting` · `VLAN` · `IEEE 802.1Q` · `Router-on-a-Stick` · `OSPF` · `WAN Failover` · `DHCP Relay` · `DNS` · `HTTP` · `NAT/PAT` · `Extended ACL` · `Troubleshooting` · `Network Security`

---

**Educational portfolio project — 2026.** Feedback and suggestions for improving the architecture are welcome.
