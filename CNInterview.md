# Computer Networks: Interview Revision Notes (Amazon-style SDE prep)

> **Primary source:** Gate Smashers, *Computer Networks Interview Questions* (25 questions).
> **Legend:** `[GS Q#]` = covered on the source page. `[ADDED]` = not on the page but commonly asked in SDE / Amazon interviews (HTTP, TCP internals, load balancers, routing, AWS networking, etc.).
> **How to use:** Part A = fundamentals, Part B = IP/subnetting, Part C = transport, Part D = application layer, Part E = security & troubleshooting, Part F = Amazon/system-design layer, Part G = rapid-fire sheet.

---

## Table of Contents

**Part A: Models and Devices**
1. [OSI Model](#1-osi-model-gs-q1)
2. [OSI vs TCP/IP](#2-osi-vs-tcpip-gs-q2)
3. [Encapsulation / De-encapsulation](#3-encapsulation--de-encapsulation-gs-q3)
4. [Hub vs Switch vs Router](#4-hub-vs-switch-vs-router-gs-q4)
5. [MAC vs IP address](#5-why-both-mac-and-ip-gs-q5)
6. [Switch MAC learning](#6-how-a-switch-learns-gs-q6)
7. [ARP](#7-arp-gs-q7)
8. [SPOF](#8-single-point-of-failure-gs-q8)

**Part B: IP Layer**
9. [IPv4 vs IPv6](#9-ipv4-vs-ipv6-gs-q9)
10. [NAT / PAT](#10-nat--pat-gs-q10)
11. [Subnetting](#11-subnetting-gs-q11--method)
12. [DHCP DORA](#12-dhcp-dora-gs-q12)
13. [Direct vs gateway delivery](#13-direct-vs-default-gateway-gs-q13)
14. [Traceroute](#14-traceroute-gs-q14)
15. [MTU and fragmentation](#15-mtu-and-fragmentation-gs-q15)
16. [Routing protocols (RIP/OSPF/BGP)](#16-routing-protocols-added)
17. [VLAN, STP, ICMP](#17-vlan-stp-icmp-added)

**Part C: Transport Layer**
18. [TCP vs UDP](#18-tcp-vs-udp-gs-q16)
19. [Three-way handshake](#19-three-way-handshake-gs-q17)
20. [Reliable, ordered delivery](#20-how-tcp-is-reliable-gs-q18)
21. [Ports and sockets](#21-ports-and-sockets-gs-q19)
22. [TCP teardown and states](#22-tcp-teardown-and-states-added)
23. [Flow control vs congestion control](#23-flow-control-vs-congestion-control-added)

**Part D: Application Layer**
24. [DNS](#24-dns-gs-q20)
25. [HTTPS / TLS](#25-https--tls-gs-q21)
26. [What happens when you type a URL](#26-what-happens-when-you-enter-a-url-gs-q22)
27. [HTTP essentials (versions, methods, status codes, cookies)](#27-http-essentials-added)

**Part E: Troubleshooting and Security**
28. [Wi-Fi connected but no websites](#28-troubleshooting-wi-fi-connected-no-websites-gs-q23)
29. [Breach response](#29-responding-to-a-suspected-breach-gs-q24)
30. [DDoS protection](#30-ddos-protection-gs-q25)
31. [Common attacks and defenses](#31-common-attacks-and-defenses-added)

**Part F: Amazon / System-Design Layer**
32. [Load balancers, proxies, CDN](#32-load-balancers-proxies-cdn-added)
33. [AWS networking cheat sheet](#33-aws-networking-cheat-sheet-added)
34. [Real-time protocols (WebSocket, SSE, long polling)](#34-real-time-protocols-added)

**Part G: Quick Reference**
35. [Pitfalls](#35-common-pitfalls-and-misconceptions)
36. [Rapid-fire Q&A](#36-rapid-fire-qa)
37. [One-page cheat sheet](#37-one-page-cheat-sheet)

---

# PART A: MODELS AND DEVICES

## 1. OSI Model `[GS Q1]`

Seven-layer **reference model**; each layer serves the one above and uses the one below.

| # | Layer | Responsibility | PDU | Examples / devices |
|---|---|---|---|---|
| 7 | **Application** | Network services to applications | Data | HTTP, DNS, SMTP, FTP |
| 6 | **Presentation** | Data representation: translation, compression, encryption | Data | TLS (often mapped here), JPEG, ASCII/UTF |
| 5 | **Session** | Establish, manage, terminate dialogs; sync points | Data | NetBIOS, RPC |
| 4 | **Transport** | Process-to-process delivery; segmentation; ports; reliability and flow control (if supported) | Segment / Datagram | TCP, UDP |
| 3 | **Network** | Logical addressing and routing between networks | Packet | IP, ICMP; **router** |
| 2 | **Data Link** | Node-to-node delivery on a local link; framing; MAC addressing; error detection | Frame | Ethernet, Wi-Fi; **switch** |
| 1 | **Physical** | Raw bits as electrical / optical / radio signals | Bits | Cables, hubs, repeaters |

**Mnemonic (7 to 1):** *All People Seem To Need Data Processing.*

**Key lines to say:** "Layers separate concerns for design, interoperability and troubleshooting. Real stacks don't implement seven separate components, but the model is how we reason about responsibilities."

---

## 2. OSI vs TCP/IP `[GS Q2]`

```
   OSI                         TCP/IP (4-layer)           TCP/IP (5-layer)
+--------------+
| 7 Application|
| 6 Presentation|  ------->   +-----------------+        +-----------------+
| 5 Session    |              |   Application   |        |   Application   |
+--------------+              +-----------------+        +-----------------+
| 4 Transport  |  ------->    |   Transport     |        |   Transport     |
+--------------+              +-----------------+        +-----------------+
| 3 Network    |  ------->    |   Internet      |        |   Network (IP)  |
+--------------+              +-----------------+        +-----------------+
| 2 Data Link  |              |   Link /        |        |   Data Link     |
| 1 Physical   |  ------->    |   Network Access|        |   Physical      |
+--------------+              +-----------------+        +-----------------+
```

| Basis | OSI | TCP/IP |
|---|---|---|
| Layers | 7 | Commonly 4 (some texts 5) |
| Nature | Conceptual reference framework | Model of the **deployed** Internet protocol suite |
| Upper layers | App, Presentation, Session separate | Merged into Application |
| Lower layers | Data Link + Physical separate | Often merged (Link / Network Access) |
| Protocol coupling | Not tied to a protocol suite | Tied to IP, TCP, UDP, HTTP, DNS |
| Real use | Design and troubleshooting vocabulary | Actual protocol behaviour |

---

## 3. Encapsulation / De-encapsulation `[GS Q3]`

```
SENDER (encapsulation, going DOWN)            RECEIVER (de-encapsulation, going UP)

 [        HTTP data         ]  Application     ^  [        HTTP data         ]
 [ TCP hdr | HTTP data      ]  Segment         |  [ TCP hdr | HTTP data      ]
 [ IP hdr | TCP hdr | data  ]  Packet          |  [ IP hdr | TCP hdr | data  ]
 [ Eth hdr | IP | TCP | data | FCS ] Frame     |  [ Eth hdr | ... | FCS ]
 0101010101...                 Bits  --------->   0101010101...
```

| Basis | Encapsulation | De-encapsulation |
|---|---|---|
| Where | Sender, down the stack | Receiver, up the stack |
| What happens | Each layer adds header (Ethernet also adds **FCS trailer**) | Each layer processes and strips its header, passes payload up |
| Order | Data -> segment -> packet -> frame -> bits | Bits -> frame -> packet -> segment -> data |

---

## 4. Hub vs Switch vs Router `[GS Q4]`

| Basis | Hub | Switch (L2) | Router (L3) |
|---|---|---|---|
| OSI layer | 1 | 2 | 3 |
| Data unit | Bits/signals | Frames | Packets |
| Forwarding basis | **None**: repeats to all other ports | **Destination MAC** + MAC table (per VLAN) | **Destination IP** + routing table |
| Unknown destination | Always repeats everywhere | **Floods** within VLAN (except ingress port) | Drops / uses default route |
| Broadcast domain | One big one | One **per VLAN** | **Separates** broadcast domains |
| Collision domain | One shared | One per port | One per interface |
| Connects | Devices on a segment | Devices within a LAN/VLAN | Different IP networks |

---

## 5. Why Both MAC and IP? `[GS Q5]`

```
Host A (192.168.1.10)  --->  Router  --->  ... --->  Server (203.0.113.5)

Hop 1 frame:  src MAC = A      dst MAC = Router-LAN-side     } IP packet: src=192.168.1.10
Hop 2 frame:  src MAC = R-WAN  dst MAC = next-hop router      }            dst=203.0.113.5
(MACs change at every hop; IP src/dst stay the same end-to-end, unless NAT rewrites them)
```

| | IP address | MAC address |
|---|---|---|
| Layer | 3 (Network) | 2 (Data Link) |
| Question it answers | "Where is the packet ultimately going?" | "Which interface gets this frame on THIS link?" |
| Scope | Across networks | Single local link |
| At routers | Preserved end-to-end (except NAT) | **Rewritten each hop** |

**One-liner:** IP gets you across networks, MAC gets you across the next link.

---

## 6. How a Switch Learns `[GS Q6]`

**Learn from the SOURCE MAC, forward by the DESTINATION MAC.**

```
Frame arrives on port P in VLAN V
   |
   +-- 1. LEARN: record (src MAC, port P, VLAN V) in MAC/CAM table (refresh age timer)
   |
   +-- 2. FORWARD by dst MAC:
         known unicast          -> send only out the mapped port
         dst on same port as in -> FILTER (drop)
         unknown unicast        -> FLOOD all ports in VLAN except ingress
         broadcast              -> FLOOD all ports in VLAN except ingress
   |
   +-- 3. AGING: entries expire after inactivity (default commonly ~300 s) so moves/disconnects adapt
```

---

## 7. ARP `[GS Q7]`

Maps **IPv4 next-hop -> MAC** on the local link.

```
Host A wants to send to 192.168.1.20 (same subnet)

1. Check ARP cache ----> hit? send frame.
2. Miss: broadcast ARP Request  "Who has 192.168.1.20? Tell 192.168.1.10"   (dst MAC ff:ff:ff:ff:ff:ff)
3. Owner replies (unicast) ARP Reply "192.168.1.20 is at aa:bb:cc:dd:ee:ff"
4. A caches mapping, sends the Ethernet frame.
```

- **Remote destination?** ARP for the **default gateway's IP**, never for the remote host.
- **Scope:** local broadcast domain only (routers don't forward L2 broadcasts).
- **IPv6:** no ARP; uses **Neighbor Discovery (ICMPv6)**.
- `[ADDED]` **Gratuitous ARP:** a host announces its own IP-MAC mapping (used for failover and duplicate-IP detection). **ARP spoofing** is the attack on this unauthenticated protocol (see Section 31).

---

## 8. Single Point of Failure `[GS Q8]`

A **SPOF** is any component/link/service whose failure takes down a required function because no redundant alternative exists.

| Example SPOF | Mitigation |
|---|---|
| Single edge router / firewall | Redundant pair (active-passive / active-active), VRRP/HSRP |
| One core switch | Dual core + redundant uplinks |
| Single ISP link | Multi-homing (2 ISPs) |
| Sole DNS server | Multiple resolvers / authoritative servers across locations |
| Single power supply/feed | Dual PSU, UPS, separate feeds |
| Single AZ / region (`[ADDED]`) | Multi-AZ, multi-region |

**Interview gotchas**
- Redundant devices that **share a hidden dependency** (same power, same uplink, same rack) are still a SPOF.
- Redundancy is useless without **health checks and tested failover**.

---

# PART B: IP LAYER

## 9. IPv4 vs IPv6 `[GS Q9]`

| Basis | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits (~4.3 billion) | 128 bits |
| Notation | Dotted decimal `192.168.1.10` | Hex groups `2001:db8::10` |
| Header | Variable 20-60 bytes (options inline) | **Fixed 40 bytes**; extension headers |
| Fragmentation | Source **or routers** (if DF not set) | **Source only**; routers never fragment |
| Address resolution | ARP | Neighbor Discovery (ICMPv6) |
| Broadcast | Yes | **No** (multicast; anycast supported) |
| Configuration | Manual / DHCP | SLAAC / DHCPv6 |
| NAT | Common (address conservation) | Normally not needed |
| Header checksum | Yes | **Removed** `[ADDED]` |
| Coexistence | Dual-stack during transition | Dual-stack / tunnelling |

**Special IPv4 ranges `[ADDED]`**

| Range | Meaning |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Private (RFC 1918) |
| `127.0.0.0/8` | Loopback |
| `169.254.0.0/16` | Link-local (DHCP failed; APIPA) |
| `224.0.0.0/4` | Multicast |
| `255.255.255.255` | Limited broadcast |

---

## 10. NAT / PAT `[GS Q10]`

**PAT (NAPT / NAT overload)** lets many private hosts share **one** public IPv4 address by also rewriting the **source port**.

```
Private LAN                        NAT gateway                     Internet
10.0.0.5:51000 --->  [ src 10.0.0.5:51000  ->  203.0.113.1:40001 ] ---> 93.184.216.34:443
10.0.0.6:51000 --->  [ src 10.0.0.6:51000  ->  203.0.113.1:40002 ] ---> 93.184.216.34:443

NAT table:
  (10.0.0.5, 51000, tcp) <-> (203.0.113.1, 40001)
  (10.0.0.6, 51000, tcp) <-> (203.0.113.1, 40002)

Reply to 203.0.113.1:40002  ->  table lookup  ->  rewrite dst to 10.0.0.6:51000  ->  deliver
```

| Point | Detail |
|---|---|
| Table | Per-flow entries; expire on idle (timeouts differ for TCP/UDP) |
| Checksums | Updated when IP/port rewritten |
| Security | NAT is **not a firewall**; it only hides internal addressing |
| `[ADDED]` Limits | ~64k ports per public IP per protocol limits concurrent flows to one destination; breaks end-to-end addressing (needs port forwarding, STUN/TURN/ICE for P2P/VoIP) |
| `[ADDED]` Types | Static NAT (1:1), Dynamic NAT (pool), PAT (many:1) |

---

## 11. Subnetting `[GS Q11]` + Method

### The worked problem: `192.168.10.70/26`

| Item | Value |
|---|---|
| Mask | `255.255.255.192` (26 network bits, 6 host bits) |
| Block size | 256 - 192 = **64** (interesting octet = 4th) |
| Subnets in that octet | 0-63, 64-127, 128-191, 192-255 |
| 70 falls in | 64-127 |
| **Network address** | **192.168.10.64** |
| **Broadcast address** | **192.168.10.127** |
| **Usable hosts** | 2^6 - 2 = **62** (`.65` to `.126`) |

> The source page contains a small typo in its explanation ("192 = 64"); the correct step is **block size = 256 - 192 = 64**.

### 5-step method (works for any prefix)

```
1. Host bits   h = 32 - prefix          (/26 -> 6)
2. Hosts       = 2^h - 2                (62)
3. Block size  = 2^h  (in last octet if h<=8)   (64)
4. Network     = largest multiple of block size <= address's octet   (70 -> 64)
5. Broadcast   = network + block - 1    (64 + 63 = 127)
              First usable = network+1, last usable = broadcast-1
```

### Quick reference table

| Prefix | Mask | Block (last octet) | Usable hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2 (point-to-point, RFC 3021) |
| /32 | 255.255.255.255 | 1 | single host |

**Practice drill:** `10.1.5.200/27` -> block 32; 200 = 6x32 +8, so network `10.1.5.192`, broadcast `10.1.5.223`, usable 30.

`[ADDED]` **CIDR / VLSM:** CIDR = classless prefix notation + route aggregation (supernetting). VLSM = different prefix lengths in one address plan to avoid waste.
`[ADDED]` **AWS note:** AWS reserves **5 addresses** per subnet (network, VPC router, DNS, future use, broadcast), so a /28 gives 11 usable.

---

## 12. DHCP DORA `[GS Q12]`

```
Client                                              Server(s)
  | ---- DHCPDISCOVER (broadcast, src 0.0.0.0) ----->  |   D: "Any DHCP server?"
  | <--- DHCPOFFER  (IP, mask, gw, DNS, lease)  -----  |   O: "Offer: 192.168.1.50"
  | ---- DHCPREQUEST (broadcast, picks one offer) --->  |   R: "I'll take that one" (others withdraw)
  | <--- DHCPACK  (lease confirmed) -----------------  |   A: "Confirmed"
```

- **Transport:** UDP; server **67**, client **68**.
- **Gives:** IP, subnet mask, default gateway, DNS servers, **lease time**.
- **Renewal:** client tries at ~50% of lease (T1) and rebinds at ~87.5% (T2). `[ADDED]`
- **DHCP relay agent:** forwards broadcasts to a central server across routers. `[ADDED]`
- **No DHCP reply?** Host self-assigns `169.254.x.x` (APIPA).

---

## 13. Direct vs Default Gateway `[GS Q13]`

**Do a routing-table lookup, don't just compare subnets.** Longest-prefix match wins; ties broken by metric/preference.

```
dst IP --> routing table lookup (longest prefix match)
              |
      +-------+---------------------------+
      | on-link (connected) route          | route with next-hop router (incl. default 0.0.0.0/0)
      v                                    v
 ARP/ND for the DESTINATION host       ARP/ND for the NEXT-HOP ROUTER
 frame dst MAC = host                  frame dst MAC = router
 IP dst = host                         IP dst = STILL the final host
```

- **Default gateway** = next hop of the default route `0.0.0.0/0`, used only when nothing more specific matches.
- Hosts may have multiple interfaces/routes (e.g. VPN splits), so not all off-subnet traffic uses the default gateway.

---

## 14. Traceroute `[GS Q14]`

```
Probe TTL=1 ---> R1 : TTL hits 0 -> R1 drops, returns ICMP Time Exceeded  => hop 1 = R1
Probe TTL=2 ---> R1 (TTL->1) ---> R2 : expires -> ICMP Time Exceeded      => hop 2 = R2
...
Probe TTL=n ---> destination replies:
      UDP probes -> ICMP Port Unreachable      ICMP probes -> Echo Reply      TCP probes -> SYN-ACK/RST
```

| Point | Detail |
|---|---|
| IPv6 | Uses **Hop Limit**, ICMPv6 Time Exceeded |
| `* * *` | No reply (ICMP rate-limited / filtered). **Not necessarily a failure** |
| Limitations | Shows only responding routers; return path may differ (asymmetric routing); load balancing (ECMP) can show different paths |
| Tools `[ADDED]` | Linux/mac `traceroute` (UDP default), Windows `tracert` (ICMP), `mtr` (continuous traceroute + loss stats) |

---

## 15. MTU and Fragmentation `[GS Q15]`

| | IPv4 | IPv6 |
|---|---|---|
| Router, packet > next-link MTU | Fragments if DF=0; if **DF=1** drops + ICMP "Fragmentation Needed" | **Never fragments**; drops + ICMPv6 "Packet Too Big" |
| Who may fragment | Source or router | **Source only** (Fragment extension header) |
| Reassembly | Destination host | Destination host |

- **Cost:** loss of any one fragment kills the whole packet; extra header overhead.
- **PMTUD:** sender discovers the path MTU using the "too big" ICMP messages. For TCP, **MSS** (typically MTU - 40 for IPv4: 1500 - 20 - 20 = **1460**) is chosen to avoid fragmentation.
- `[ADDED]` **PMTUD black hole:** firewalls that block all ICMP break PMTUD; large packets silently vanish. A classic production bug.
- `[ADDED]` Ethernet MTU = 1500; jumbo frames ~9000 (inside datacenters/VPC, e.g. AWS supports 9001 within a VPC).

---

## 16. Routing Protocols `[ADDED]`

| Type | Idea | Algorithm | Examples | Notes |
|---|---|---|---|---|
| **Static** | Manually configured | n/a | | Simple, no auto-failover |
| **Distance vector** | Share routing table with neighbours | Bellman-Ford | RIP (max 15 hops) | Slow convergence, count-to-infinity |
| **Link state** | Flood link states; each router builds full topology | Dijkstra (SPF) | **OSPF**, IS-IS | Fast convergence; intra-AS |
| **Path vector** | Advertise full AS-path; policy-based | Path selection by attributes | **BGP** | The Internet's inter-AS protocol |

```
  AS 100 (OSPF inside) <==== BGP (eBGP) ====> AS 200 (OSPF inside)
  IGP = within an Autonomous System,  EGP/BGP = between Autonomous Systems
```

- **BGP** is policy-driven (not "shortest"), runs over **TCP port 179**; BGP misconfigurations/hijacks cause major outages.
- **ECMP:** equal-cost multipath; spreads flows (hash of 5-tuple) over equal paths. Basis for datacenter fabrics.
- **Anycast:** same IP advertised from many locations; BGP routes users to the nearest. Used by DNS roots, CDNs.

---

## 17. VLAN, STP, ICMP `[ADDED]`

**VLAN:** logical L2 segmentation on shared switches. Each VLAN = its own broadcast domain; inter-VLAN traffic needs a **router / L3 switch**. Trunk ports carry multiple VLANs using **802.1Q tags**.

**STP (Spanning Tree Protocol):** redundant L2 links create loops -> broadcast storms (Ethernet frames have no TTL). STP blocks redundant ports to form a loop-free tree and unblocks on failure.

**ICMP:** control/diagnostic protocol at the network layer (not a transport protocol; no ports).

| Message | Used by |
|---|---|
| Echo Request/Reply | `ping` |
| Time Exceeded | `traceroute`, TTL expiry |
| Destination Unreachable (incl. frag needed, port unreachable) | PMTUD, errors |
| Packet Too Big (ICMPv6) | IPv6 PMTUD |

---

# PART C: TRANSPORT LAYER

## 18. TCP vs UDP `[GS Q16]`

| Basis | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Data model | **Byte stream** (no message boundaries) | **Datagrams** (boundaries preserved) |
| Reliability / ordering | Yes (ACK, retransmit, sequence numbers) | None built-in |
| Flow control | Yes (receive window) | No |
| Congestion control | Yes | No |
| Header | 20-60 bytes | **8 bytes** |
| Checksum | Mandatory | Optional in IPv4, **required in IPv6** |
| Typical uses | HTTP/1.1, HTTP/2, SSH, SMTP, FTP, DB connections | DNS (mostly), DHCP, VoIP/video, gaming, **QUIC/HTTP/3**, NTP |

**Say this:** UDP isn't "faster"; it avoids setup, retransmission and head-of-line blocking, so apps that want timeliness (or build their own reliability, e.g. QUIC) use it.

---

## 19. Three-Way Handshake `[GS Q17]`

```
Client                                    Server
  | --- SYN, seq=x ---------------------->  |   "I want to talk; my initial seq = x"
  | <-- SYN-ACK, seq=y, ack=x+1 ----------  |   "OK; my initial seq = y; got your x"
  | --- ACK, ack=y+1 -------------------->  |   "Got your y"   -> ESTABLISHED both sides
```

**Why three?**
1. Both sides must **choose and acknowledge their own ISNs** (full-duplex byte stream).
2. After SYN-ACK the server still doesn't know the client received **its** ISN; the final ACK proves both directions work.
3. Protects against **stale/duplicate SYNs** (old delayed SYN cannot complete the connection without the original initiator's ACK).

`[ADDED]` Related: **SYN flood** exploits half-open connections (server holds state after SYN-ACK). **SYN cookies** let the server avoid storing state until the final ACK arrives. A random ISN also helps against spoofing/prediction.

---

## 20. How TCP is Reliable `[GS Q18]`

```
Sender                                    Receiver
 seq 1000-1099 ------------------------>  got -> ACK 1100  (next byte expected)
 seq 1100-1199 ---X (lost)
 seq 1200-1299 ------------------------>  gap! buffer it, ACK 1100 again (duplicate ACK)
 seq 1300-1399 ------------------------>  ACK 1100 (dup ACK #2, #3)
 3 dup ACKs -> FAST RETRANSMIT 1100-1199  -> receiver now ACKs 1400 (cumulative)
 (or RTO timeout -> retransmit)
```

| Mechanism | Role |
|---|---|
| **Sequence numbers** (per byte) | Ordering, duplicate detection |
| **Cumulative ACK** ("next byte expected") | Confirms everything before it |
| **SACK** (optional) | Reports non-contiguous received ranges, so only missing data is resent |
| **Checksum** | Corrupt segments discarded -> no ACK -> retransmit |
| **Retransmission** | On **RTO** (timer) or **3 duplicate ACKs** (fast retransmit) |
| **Receive buffering** | Out-of-order data held; only contiguous bytes handed to app |
| **Windowing** | Pipelining of many segments instead of stop-and-wait |

---

## 21. Ports and Sockets `[GS Q19]`

- **IP** gets the packet to the host; **protocol + port** gets it to the right process.
- **Socket** = OS endpoint abstraction `(protocol, local IP, local port)` for listening; a connected TCP socket is identified by the **5-tuple**.

```
5-tuple = (protocol, src IP, src port, dst IP, dst port)

Server listens on  TCP 203.0.113.5:443   <-- one LISTEN socket
Client A 1.1.1.1:50001 ---> :443   -> own connected socket
Client B 2.2.2.2:50001 ---> :443   -> own connected socket   (different 5-tuple => distinct)
```

- TCP/443 and UDP/443 are **different endpoints**.
- Two processes can't normally bind the same (IP, protocol, port) (`SO_REUSEPORT` is an OS-specific controlled exception, used for multi-process servers).

**Port ranges `[ADDED]`:** well-known 0-1023, registered 1024-49151, ephemeral/dynamic ~49152-65535 (Linux default ~32768-60999).

| Port | Service | Port | Service |
|---|---|---|---|
| 20/21 | FTP | 110 / 143 | POP3 / IMAP |
| 22 | SSH | 443 | HTTPS |
| 25 | SMTP | 3306 | MySQL |
| 53 | DNS (UDP/TCP) | 5432 | PostgreSQL |
| 67/68 | DHCP | 6379 | Redis |
| 80 | HTTP | 3389 | RDP |

---

## 22. TCP Teardown and States `[ADDED]`

```
Active closer                             Passive closer
  | --- FIN ---------------------------->  |  FIN_WAIT_1                    CLOSE_WAIT
  | <-- ACK ----------------------------  |  FIN_WAIT_2
  | <-- FIN ----------------------------  |  (app calls close)             LAST_ACK
  | --- ACK ---------------------------->  |  TIME_WAIT (2 x MSL) -> CLOSED   CLOSED
```

| State | Meaning / why it matters |
|---|---|
| LISTEN | Server waiting for SYN |
| SYN_RECEIVED | Half-open (SYN flood target) |
| ESTABLISHED | Normal data transfer |
| **TIME_WAIT** | Held by the **active closer** for 2xMSL so late duplicates die and the final ACK can be re-sent. Many TIME_WAITs = lots of short-lived outbound connections (use connection pooling / keep-alive) |
| **CLOSE_WAIT** | Peer closed; **your app hasn't called close()**. A pile-up = **application bug (socket leak)** |

- **RST:** abrupt reset (closed port, aborted connection).
- **Half-close:** one side sends FIN but can still receive.
- Inspect: `ss -tan`, `netstat -an`.

---

## 23. Flow Control vs Congestion Control `[ADDED]`

| | Flow control | Congestion control |
|---|---|---|
| Protects | **Receiver** from being overrun | **Network** from overload |
| Signal | Receiver's advertised window (**rwnd**) | Inferred: loss, RTT growth, ECN marks |
| Sender limit | `min(rwnd, cwnd)` bytes in flight | |

```
cwnd (segments)
  ^                        loss (timeout)       |  Slow start: cwnd doubles each RTT (exponential)
  |             /\          -> cwnd=1, ssthresh= | until cwnd >= ssthresh
  |           /   \  ... cwnd/2                  |  Congestion avoidance: +1 MSS per RTT (additive)
  |   ssthresh/     \_                           |  3 dup ACKs -> fast retransmit/recovery:
  |   _______/        \_/                        |      halve cwnd (multiplicative decrease), no restart
  |  /  slow start                               |  => AIMD (additive increase, multiplicative decrease)
  +----------------------------------------> time
```

- Algorithms: Reno, **CUBIC** (Linux default), **BBR** (model-based, uses bandwidth and RTT).
- **Bandwidth-delay product (BDP)** = bandwidth x RTT = data needed in flight to fill the pipe; why long-fat networks need large windows.
- **Head-of-line (HOL) blocking:** one lost TCP segment stalls everything behind it on that connection (HTTP/2 over TCP suffers; **QUIC fixes it per stream**).

---

# PART D: APPLICATION LAYER

## 24. DNS `[GS Q20]`

```
Browser/OS cache -> Recursive resolver cache -> (miss) ->
   Root server    : "ask the .com TLD servers"          (referral)
   TLD (.com)     : "ask ns1.example.com"               (referral)
   Authoritative  : "www.example.com A 93.184.216.34, TTL 300"   (answer)
Resolver caches by TTL and returns to client.
```

| Record | Purpose |
|---|---|
| **A / AAAA** | Name -> IPv4 / IPv6 |
| **CNAME** | Alias to another name (resolver follows it) |
| **NS** | Delegation to name servers |
| **MX** | Mail servers |
| **TXT** | Arbitrary text (SPF, DKIM, verification) |
| **PTR** | Reverse lookup (IP -> name) |
| **SOA** | Zone authority info |

- **Transport:** UDP/53 by default; TCP/53 for zone transfers and large responses (also DNS-over-TCP fallback, DoT/DoH for privacy). 
- **Recursive vs iterative:** client->resolver is recursive; resolver->root/TLD/authoritative is iterative (referrals).
- `[ADDED]` **TTL tradeoff:** low TTL = faster failover/changes, more query load; high TTL = fewer queries but slow propagation.
- `[ADDED]` **DNS load balancing / GSLB:** return different IPs by geography, health, weights (e.g. Route 53). Caching means failover is only as fast as the TTL.
- `[ADDED]` **Negative caching:** NXDOMAIN answers are cached too.
- Tools: `dig example.com`, `nslookup`, `dig +trace`.

---

## 25. HTTPS / TLS `[GS Q21]`

**HTTPS = HTTP over TLS** -> confidentiality, integrity, server authentication.

```
Client                                         Server
  | ---- ClientHello (versions, ciphers, key share) ----> |
  | <--- ServerHello + Certificate + key share + Finished |   TLS 1.3: 1-RTT
  |   verify cert chain / hostname / validity / signature |
  | ---- Finished ---------------------------------->     |
  |  ===== symmetric-key encrypted HTTP traffic =====     |
```

| Concept | Detail |
|---|---|
| **Certificate validation** | Chains to a trusted CA; hostname matches (SAN); not expired/revoked; server proves private-key possession |
| **Key agreement** | Ephemeral Diffie-Hellman (ECDHE): session keys derived, never sent |
| **Forward secrecy** | Stolen long-term key can't decrypt past sessions |
| **Bulk encryption** | **Symmetric** AEAD (e.g. AES-GCM, ChaCha20-Poly1305): fast. Asymmetric crypto is used only for handshake/auth |
| **Integrity** | AEAD detects tampering |
| `[ADDED]` TLS 1.2 vs 1.3 | 1.3: 1-RTT handshake, drops weak ciphers/RSA key exchange, mandatory forward secrecy; supports 0-RTT resumption (replay risk) |
| `[ADDED]` SNI | Client sends hostname in ClientHello so one IP can host many certs |
| `[ADDED]` mTLS | Client also presents a certificate (service-to-service auth) |

**Limits:** HTTPS doesn't prove the site is honest or bug-free, and doesn't protect data after the server decrypts it. HTTP/3 runs over **QUIC (UDP)** with TLS built in.

---

## 26. What Happens When You Enter a URL `[GS Q22]`

**The classic. Practise telling it end-to-end in ~2 minutes.**

```
 1. Parse URL (scheme, host, port, path, query, #fragment -> never sent to server)
 2. Local checks: browser cache / service worker / HSTS list / existing connection
 3. DNS: browser -> OS -> recursive resolver -> root -> TLD -> authoritative  => IP(s)
 4. Routing: host table lookup -> next hop = default gateway; ARP for gateway MAC
          -> frame to router -> hop-by-hop IP forwarding (NAT at the edge)
 5. Transport: TCP 3-way handshake (HTTP/1.1, 2)   or   QUIC over UDP (HTTP/3)
 6. TLS handshake (cert validation, key agreement)
 7. HTTP request: GET /path, Host:, cookies, headers
 8. Server side: CDN -> load balancer -> reverse proxy -> app server -> cache/DB
 9. HTTP response: status code, headers, body (HTML)
10. Browser: parse HTML -> fetch CSS/JS/images/fonts (reuse connection) -> build DOM/CSSOM
          -> layout -> paint -> JS may modify page further
```

**Extra points that impress:** DNS caching layers, CDN/anycast picking the nearest edge, connection reuse (keep-alive / HTTP/2 multiplexing), HSTS/redirect `http -> https`, TLS session resumption, load balancer termination of TLS.

---

## 27. HTTP Essentials `[ADDED]`

### Versions

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | **QUIC (UDP)** |
| Format | Text | Binary frames | Binary frames |
| Concurrency | Multiple connections; pipelining rarely used | **Multiplexed streams** on one connection | Multiplexed streams, **no TCP HOL blocking** |
| Headers | Plain, repeated | **HPACK** compression | QPACK |
| Handshake | TCP + TLS (2-3 RTT) | TCP + TLS | ~1 RTT (0-RTT resumption) |

### Methods

| Method | Safe | Idempotent | Typical use |
|---|---|---|---|
| GET | Yes | Yes | Read |
| HEAD | Yes | Yes | Headers only |
| POST | No | **No** | Create / actions |
| PUT | No | Yes | Replace |
| PATCH | No | Not guaranteed | Partial update |
| DELETE | No | Yes | Remove |

*Idempotent = repeating gives the same server state. This matters for **safe retries** in distributed systems.*

### Status codes

| Class | Examples |
|---|---|
| 1xx Informational | 101 Switching Protocols (WebSocket) |
| 2xx Success | 200 OK, 201 Created, 204 No Content |
| 3xx Redirect | 301 Permanent, 302/307 Temporary, 304 Not Modified |
| 4xx Client error | 400 Bad Request, 401 Unauthorized (unauthenticated), 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests |
| 5xx Server error | 500 Internal, 502 Bad Gateway, **503 Service Unavailable**, **504 Gateway Timeout** |

### State, caching, misc

- **HTTP is stateless**; state via **cookies** (`Set-Cookie`; flags `HttpOnly`, `Secure`, `SameSite`), sessions, or tokens (JWT).
- **Caching:** `Cache-Control`, `ETag` / `If-None-Match` (-> 304), `Last-Modified`.
- **Keep-alive** reuses a TCP connection for many requests.
- **CORS** is a *browser* policy using `Origin` / `Access-Control-Allow-*` headers; not a server-side security boundary.
- **REST vs gRPC:** REST = JSON over HTTP, resource-oriented; gRPC = protobuf over HTTP/2, typed, streaming, low overhead (common for internal microservices).

---

# PART E: TROUBLESHOOTING AND SECURITY

## 28. Troubleshooting: Wi-Fi Connected, No Websites `[GS Q23]`

**Strategy: scope first, then walk up the stack from the device outward. Each test isolates one layer.**

```
 Step 1  Scope        Do other devices work?      yes -> problem is THIS device
                                                  no  -> AP / router / WAN / DNS / ISP
 Step 2  L1/L2        Right SSID? signal? airplane mode?
 Step 3  IP config    Valid IP / mask / gateway / DNS?     169.254.x.x => DHCP failed
 Step 4  Gateway      Reach default gateway?       no -> local network / AP / VLAN / filtering
 Step 5  Internet     Reach a public IP (e.g. 8.8.8.8)?    no -> router / WAN / ISP
 Step 6  DNS          Resolve a name?              IP works but names fail -> DNS problem
 Step 7  App layer    Captive portal? proxy? VPN? firewall/AV? browser/extension? try other browser
```

| Symptom | Likely layer / cause | Fix direction |
|---|---|---|
| Connected, `169.254.x.x` | DHCP failure | Renew lease, check DHCP server/AP |
| Can't ping gateway | L2 / Wi-Fi / AP isolation | Reconnect, check AP, VLAN |
| Ping 8.8.8.8 OK, `ping google.com` fails | **DNS** | Fix resolver settings / DNS service |
| Everything pings, browser fails | Proxy, captive portal, VPN, security software, browser | Check proxy, sign in, disable VPN, test another browser |
| Some sites only | DNS filtering, MTU issue, IPv6 broken | Test by IP, check MTU/IPv6 |

**Commands `[ADDED]`**

```bash
ipconfig /all   |  ip a ; ip route         # IP, gateway, DNS
ping <gateway> ; ping 8.8.8.8              # L3 reachability (ICMP may be blocked!)
nslookup example.com | dig example.com     # DNS
traceroute / tracert / mtr <host>          # path and loss
curl -v https://example.com                # DNS + TCP + TLS + HTTP in one verbose trace
ss -tulpn | netstat -an                    # listening ports / connection states
tcpdump -i eth0 port 53                    # packet capture (Wireshark GUI)
```

> A failed ping isn't conclusive (ICMP is often filtered). Corroborate with `curl`/`nc` on a TCP port.

---

## 29. Responding to a Suspected Breach `[GS Q24]`

Follow the **incident-response lifecycle** (NIST style):

```
Preparation -> Detection & Analysis -> Containment -> Eradication -> Recovery -> Post-incident review
   (runbooks, logging,    (validate, triage,       (isolate hosts,  (remove malware,  (rebuild from   (timeline, root cause,
    contacts)              scope, IOCs)             block, disable    persistence,      known-good,     fixes, update controls)
                                                    creds)            patch, rotate)    monitor)
```

| Phase | Key actions |
|---|---|
| Validate / triage | Correlate logs/alerts; severity; affected assets and accounts |
| Contain | Isolate hosts/segments, block IOCs, disable/restrict compromised accounts, **without destroying evidence** |
| Preserve evidence | Logs, packet captures, **volatile memory first**, forensic images, chain of custody |
| Scope | Entry point, lateral movement, persistence, data access/exfiltration |
| Eradicate | Remove malware/persistence, patch, fix misconfig, **rotate credentials/secrets** |
| Recover | Restore from known-good, verify, controlled reconnect, heightened monitoring |
| Communicate | Escalation, legal/regulatory/customer notifications per policy |
| Review | Blameless post-mortem; improve detection, segmentation, access control, backups |

`[ADDED]` **Amazon flavour:** emphasise **blameless COE (Correction of Error)** style review, root-cause "5 Whys", and mechanisms/metrics that prevent recurrence.

---

## 30. DDoS Protection `[GS Q25]`

**Principle:** stop attack traffic as far upstream as possible; a firewall can't recover a saturated link.

```
 Attackers (botnet)
      |
 [ Upstream: ISP / cloud scrubbing / Anycast CDN edge ]  <- absorbs + filters volumetric floods
      |
 [ WAF / bot management / rate limiting ]                  <- L7 abuse, expensive endpoints
      |
 [ Load balancers (multiple) ]  -> [ Autoscaled origins, origin locked to edge only ]
      |
 Monitoring + tested runbook + escalation contacts
```

| Attack class | Example | Defense |
|---|---|---|
| **Volumetric** | UDP flood, DNS/NTP amplification | Upstream scrubbing, Anycast/CDN capacity, BCP38 source validation |
| **Protocol / state exhaustion** | SYN flood | SYN cookies, connection limits, load-balancer SYN protection |
| **Application layer** | HTTP flood, slow-loris | WAF, rate limiting, bot detection, caching, CAPTCHA/challenges |

Also: redundant ISP links, resilient authoritative DNS, **hide/lock down origin IPs**, autoscaling, baselining normal traffic, graceful degradation, and **rehearsed** runbooks. Tune limits to avoid blocking legitimate flash crowds.

---

## 31. Common Attacks and Defenses `[ADDED]`

| Attack | Layer | How | Defense |
|---|---|---|---|
| **ARP spoofing** | L2 | Fake ARP replies -> MITM | Dynamic ARP Inspection, static ARP, port security |
| **MAC flooding** | L2 | Fill CAM table -> switch acts like hub | Port security |
| **IP spoofing** | L3 | Forged source IP | Ingress/egress filtering, uRPF |
| **SYN flood** | L4 | Half-open connections | SYN cookies, rate limits |
| **DNS poisoning/spoofing** | L7 | Fake DNS answers in cache | DNSSEC, randomised ports/IDs, trusted resolvers |
| **DNS amplification** | L7 | Small spoofed query -> large reply to victim | Disable open resolvers, rate-limit |
| **MITM** | Various | Intercept/alter traffic | TLS with proper cert validation, HSTS |
| **BGP hijack** | L3 | Bogus route announcements | RPKI, route filtering |
| **Port scan** | L4 | Probe open ports | Firewall, IDS/IPS, minimal exposure |

**Firewall types:** stateless (packet filter, per-packet rules) vs **stateful** (tracks connections, allows return traffic automatically) vs WAF (L7 HTTP rules) vs NGFW (deep inspection, app awareness).
**VPN:** encrypted tunnel (IPsec, WireGuard, OpenVPN/TLS) over an untrusted network.
**Symmetric vs asymmetric crypto:** symmetric = one shared key, fast (bulk data); asymmetric = public/private key pair, slow (key exchange, signatures, certificates).

---

# PART F: AMAZON / SYSTEM-DESIGN LAYER

## 32. Load Balancers, Proxies, CDN `[ADDED]`

### L4 vs L7 load balancer

| | L4 (transport) | L7 (application) |
|---|---|---|
| Decides on | IP + port (5-tuple) | HTTP path, host, headers, cookies |
| Speed | Very fast, low overhead | More CPU; richer features |
| Features | TCP/UDP balancing, static IP, preserves client IP | Path/host routing, TLS termination, sticky sessions, WAF, auth |
| AWS | **NLB** | **ALB** |

**Algorithms:** round robin, weighted RR, **least connections**, IP/consistent hash (affinity), least response time, power-of-two-choices.
**Health checks** remove unhealthy targets; **connection draining** finishes in-flight requests on deregistration.
**Sticky sessions** (cookie/IP hash) vs stateless services with shared session store (Redis) -> prefer stateless.
**TLS termination** at the LB offloads crypto; re-encrypt to backend if required.
**Client IP preservation:** behind L7 LB use `X-Forwarded-For`.

### Forward proxy vs reverse proxy

```
Forward proxy:  Clients ---> [Proxy] ---> Internet      (hides/controls CLIENTS; filtering, caching)
Reverse proxy:  Internet ---> [Proxy] ---> Servers      (hides/protects SERVERS; LB, TLS, caching, WAF)
```

### CDN
- Caches static (and some dynamic) content at **edge locations** near users -> lower latency and origin load; Anycast/DNS steers to nearest edge.
- Concepts: cache hit ratio, TTL, **cache invalidation**, origin shield, signed URLs; also DDoS absorption.

---

## 33. AWS Networking Cheat Sheet `[ADDED]`

| Concept | One-liner |
|---|---|
| **VPC** | Your isolated virtual network with a CIDR block (e.g. `10.0.0.0/16`) |
| **Subnet** | A CIDR slice of the VPC **in one AZ**; *public* (route to IGW) vs *private* |
| **Route table** | Decides where subnet traffic goes (local, IGW, NAT GW, peering, TGW) |
| **Internet Gateway (IGW)** | VPC <-> Internet for resources with public IPs |
| **NAT Gateway** | Lets **private** subnets go **out** to the Internet; no inbound initiation |
| **Security Group** | **Stateful**, instance/ENI-level, **allow rules only** |
| **NACL** | **Stateless**, subnet-level, allow + deny, ordered rules (need return-traffic rules) |
| **VPC Peering** | 1:1 private connectivity; **not transitive** |
| **Transit Gateway** | Hub-and-spoke for many VPCs/on-prem |
| **VPC Endpoints** | Private access to AWS services (Gateway: S3/DynamoDB; Interface: PrivateLink) |
| **Route 53** | DNS + health checks; policies: simple, weighted, latency, failover, geolocation |
| **CloudFront** | CDN |
| **ELB** | ALB (L7), NLB (L4), GWLB (appliances) |
| **Direct Connect / Site-to-Site VPN** | Private link / encrypted tunnel to on-prem |

```
Typical 3-tier layout (multi-AZ):

               Internet
                  |
              [ IGW ]
                  |
   +--------- Public subnets (AZ-a, AZ-b) ---------+
   |   ALB / NLB, NAT Gateway                      |
   +-----------------------------------------------+
   +--------- Private app subnets (AZ-a, AZ-b) ----+
   |   EC2 / ECS / EKS  (SG: only from ALB)        |
   +-----------------------------------------------+
   +--------- Private DB subnets (AZ-a, AZ-b) -----+
   |   RDS (SG: only from app tier)                |
   +-----------------------------------------------+
```

- AWS reserves 5 IPs per subnet.
- **Security Groups = stateful** (return traffic auto-allowed); **NACLs = stateless**. A favourite interview question.

---

## 34. Real-Time Protocols `[ADDED]`

| Technique | How | Direction | Use when |
|---|---|---|---|
| **Short polling** | Client repeatedly requests | Client -> server | Simple, low frequency |
| **Long polling** | Server holds request until data/timeout | Client -> server (looped) | Fallback, moderate real-time |
| **SSE** | One long-lived HTTP response stream | Server -> client | Feeds, notifications |
| **WebSocket** | HTTP Upgrade (101) -> persistent full-duplex TCP | Both | Chat, collaboration, games |
| **WebRTC** | P2P over UDP (needs STUN/TURN/ICE, NAT traversal) | Both | Video/voice |

---

# PART G: QUICK REFERENCE

## 35. Common Pitfalls and Misconceptions

- **"MAC is for local, IP is for global"** is incomplete: say MAC changes at each hop, IP (usually) end-to-end.
- A switch **learns from the source** MAC and **forwards by the destination** MAC. Don't swap them.
- ARP is for the **next hop**; it never resolves a remote host's MAC.
- A `ping` timeout doesn't prove a host is down; ICMP is often blocked. `traceroute` `* * *` isn't necessarily a failure either.
- "UDP is faster than TCP" is a loose claim; explain *why* (no handshake/retransmit/HOL blocking) and that it shifts responsibility to the app.
- TCP is a **byte stream**; message boundaries aren't preserved. UDP preserves datagram boundaries.
- NAT is **not** a firewall or a security feature by itself.
- IPv6 routers **don't fragment**; only the source does.
- Subnet math: block size is `256 - mask octet`; usable hosts = `2^h - 2` (watch /31, /32, and AWS's reserved 5).
- 401 = not authenticated; 403 = authenticated but not allowed.
- Many `CLOSE_WAIT` = **your app** isn't closing sockets; many `TIME_WAIT` = many short-lived connections.
- DNS failover is limited by **TTLs and resolver caching**.
- Redundancy with a shared dependency (power, uplink, AZ) is still a SPOF.
- HTTPS doesn't make a site trustworthy; it secures the channel and authenticates the server identity.

---

## 36. Rapid-Fire Q&A

| Q | A |
|---|---|
| Layer of router / switch / hub? | 3 / 2 / 1 |
| PDU names by layer? | Data -> segment/datagram -> packet -> frame -> bits |
| Does ARP cross routers? | No; local broadcast domain only |
| DHCP ports? | UDP 67 (server), 68 (client) |
| Why 3-way handshake? | Sync + acknowledge both ISNs, confirm both directions, reject stale SYNs |
| TCP header min / UDP header? | 20 bytes / 8 bytes |
| TCP congestion algorithm family? | AIMD (slow start, congestion avoidance, fast retransmit/recovery); CUBIC, BBR |
| Flow vs congestion control? | Receiver protection (rwnd) vs network protection (cwnd) |
| Who fragments in IPv6? | Only the source host |
| DNS default transport? | UDP/53; TCP/53 for large responses and zone transfers |
| What does `dig +trace` show? | Root -> TLD -> authoritative delegation chain |
| HTTP/3 transport? | QUIC over UDP |
| Idempotent HTTP methods? | GET, HEAD, PUT, DELETE (and OPTIONS); POST is not |
| 502 vs 503 vs 504? | Bad upstream response / unavailable or overloaded / upstream timed out |
| SG vs NACL? | Stateful, allow-only, instance-level vs stateless, allow+deny, subnet-level |
| ALB vs NLB? | L7 (HTTP-aware routing) vs L4 (fast TCP/UDP, static IP) |
| Why Anycast? | Same IP from many sites; BGP sends users to nearest (DNS, CDN, DDoS absorption) |
| How to avoid broadcast storms in L2 loops? | STP (blocks redundant ports); Ethernet has no TTL |
| Best way to see a request's DNS/TCP/TLS/HTTP timing? | `curl -v` / `curl -w`, browser DevTools Network, Wireshark |

---

## 37. One-Page Cheat Sheet

```
MODELS      OSI 7: App Pres Sess | Trans | Net | DataLink | Phys        TCP/IP 4: App | Trans | Internet | Link
PDUs        data -> segment -> packet -> frame -> bits      (encapsulate down, de-encapsulate up)
DEVICES     hub L1 (repeat) | switch L2 (dst MAC, learns SRC MAC, floods unknown) | router L3 (dst IP, LPM)
ADDRESSING  MAC = next link (changes per hop) | IP = end-to-end | ARP: IPv4->MAC, local only | IPv6 uses ND
SUBNET      block = 256 - mask | hosts = 2^h - 2 | net = floor(addr/block)*block | bcast = net+block-1
DHCP        DORA, UDP 67/68      NAT/PAT  rewrite src IP+port, per-flow table   IPv6: 128b, no broadcast, no router frag
ROUTING     longest-prefix match; default route = next hop of 0.0.0.0/0; OSPF (link-state, Dijkstra), BGP (path-vector, TCP 179)
MTU         DF + too big => ICMP; PMTUD; MSS = MTU-40; IPv6 only source fragments
TCP         SYN/SYN-ACK/ACK | seq+ACK+SACK+checksum+RTO/3-dupACK | rwnd (flow) + cwnd (congestion) | FIN/ACK x2, TIME_WAIT
UDP         8B hdr, no handshake/reliability/CC, keeps boundaries; QUIC builds reliability on top
PORTS       5-tuple identifies a connection; 22 SSH, 53 DNS, 80/443 HTTP(S), 5432 PG
DNS         cache -> resolver -> root -> TLD -> authoritative; A/AAAA/CNAME/NS/MX/TXT; TTL governs failover speed
TLS         cert chain + hostname check -> ECDHE key agreement -> symmetric AEAD; TLS1.3 = 1-RTT, forward secrecy
URL FLOW    parse -> caches -> DNS -> route/ARP -> TCP -> TLS -> HTTP -> CDN/LB/app/DB -> render
HTTP        1.1 text/TCP | 2 multiplexed/TCP | 3 QUIC/UDP; stateless (cookies); 2xx 3xx 4xx 5xx; idempotency => safe retries
TROUBLESHOOT scope -> Wi-Fi -> IP/GW/DNS config -> ping GW -> ping public IP -> DNS -> proxy/VPN/captive/FW/browser
SECURITY    IR: validate/contain/preserve/eradicate/recover/review | DDoS: upstream scrub + CDN/edge + WAF + rate limit + runbook
AWS         VPC/subnet/route table/IGW/NAT GW | SG stateful vs NACL stateless | ALB L7 / NLB L4 | Route 53 | CloudFront
```

---

### Prerequisites for these notes
- Basic familiarity with binary/decimal conversion (for subnetting) and client-server architecture.

### Coming next (suggested follow-ups)
- **Hands-on:** run `dig +trace`, `curl -v`, `traceroute`/`mtr`, and capture a TCP handshake + TLS handshake in Wireshark to make Sections 19, 24, 25 and 26 concrete.
- **System-design bridge:** load balancing and consistent hashing, CDN design, rate limiter design, and global traffic management with Route 53 + CloudFront.
- **Deep dives:** TCP congestion control (CUBIC vs BBR), QUIC internals, and BGP basics (hijacks, RPKI).
