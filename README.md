# Enterprise Network Security Lab
**GNS3 | Cisco vIOS | Wireshark | ACL Policy Design**

A fully segmented enterprise network built in GNS3 using real Cisco vIOS devices. This lab demonstrates network segmentation, ACL-based security policy enforcement, inter-VLAN routing, and traffic analysis using Wireshark.

---

## Network Architecture

The network is divided into four security zones, each with a distinct trust level and traffic policy.

| Zone | Subnet | Gateway | Trust Level |
|------|--------|---------|-------------|
| Users | 10.0.10.0/24 | 10.0.10.1 | Medium — internal employee machines |
| Servers | 10.0.20.0/24 | 10.0.20.1 | High / Restricted — domain controllers, databases |
| Management | 10.0.30.0/24 | 10.0.30.1 | Highest — IT infrastructure administration only |
| DMZ | 10.0.40.0/24 | 10.0.40.1 | Untrusted — public-facing services |

**Topology:** Cisco vIOS 15.9 Router → Cisco vIOS L2 Switch → zone endpoints (Alpine Linux VMs)

---

## Security Policy Design

### Why Four Zones?

A flat network where all devices share one subnet means a compromised endpoint has unrestricted access to servers, management interfaces, and everything else. Segmentation contains lateral movement — the primary technique attackers use after initial access.

Each zone boundary is enforced by ACLs applied at the router, not just by physical separation.

---

## ACL Policies

### DMZ_SECURITY_POLICY
The DMZ is untrusted. Public-facing services live here. This policy ensures the DMZ cannot initiate connections into any internal zone — it can only receive inbound traffic from the internet.

```
10 deny ip 10.0.40.0 0.0.0.255 10.0.10.0 0.0.0.255   ! DMZ cannot reach Users
20 deny ip 10.0.40.0 0.0.0.255 10.0.20.0 0.0.0.255   ! DMZ cannot reach Servers  
30 deny ip 10.0.40.0 0.0.0.255 10.0.30.0 0.0.0.255   ! DMZ cannot reach Management
40 permit ip any any                                    ! All other traffic permitted
```

**Security rationale:** If the web server in the DMZ is compromised, the attacker cannot pivot to internal systems. The compromise is contained at the perimeter.

---

### STAFF_SECURITY_POLICY
Staff machines need internet access and limited access to servers (HTTP/HTTPS only). They must never reach Management infrastructure directly — that zone is exclusively for IT administrators via SSH/HTTPS.

```
10 deny ip 10.0.10.0 0.0.0.255 10.0.30.0 0.0.0.255        ! Users cannot reach Management
20 permit tcp 10.0.10.0 0.0.0.255 10.0.20.0 0.0.0.255 eq www    ! HTTP to Servers allowed
30 permit tcp 10.0.10.0 0.0.0.255 10.0.20.0 0.0.0.255 eq 443   ! HTTPS to Servers allowed
40 deny ip 10.0.10.0 0.0.0.255 10.0.20.0 0.0.0.255        ! All other Server access denied
50 permit ip any any                                         ! Internet access permitted
```

**Security rationale:** Staff can browse internal web applications but cannot connect to databases, domain controllers, or management consoles directly. This limits blast radius if a staff machine is compromised.

---

### STAFF_TO_SERVER_HARDENING
An explicit hardening layer applied to the server-facing interface, enforcing the same HTTP/HTTPS restriction from the server side.

```
10 permit tcp 10.0.10.0 0.0.0.255 10.0.20.0 0.0.0.255 eq www
20 permit tcp 10.0.10.0 0.0.0.255 10.0.20.0 0.0.0.255 eq 443
30 deny ip 10.0.10.0 0.0.0.255 10.0.20.0 0.0.0.255
40 permit ip any any
```

---

## Verification & Testing

### Connectivity Tests

Each zone was verified with ping and wget tests to confirm routing and ACL enforcement.

**Users zone (10.0.10.2) — confirmed:**
- ✅ Reaches Users gateway (10.0.10.1)
- ✅ Reaches Servers zone via HTTP (wget returned server response)
- ❌ Cannot ping Servers gateway directly (ACL blocks non-HTTP/HTTPS)
- ❌ Cannot reach Management zone (ACL blocks entirely)

**Servers zone (10.0.20.2) — confirmed:**
- ✅ Reaches Servers gateway (10.0.20.1)
- ✅ Internal HTTP server running on port 80 (Python SimpleHTTP)
- ✅ Responds to HTTP requests from Users zone

**Management zone (10.0.30.2) — confirmed:**
- ✅ Reaches Management gateway (10.0.30.1)
- ✅ Isolated from all other zones except via explicit policy

**DMZ zone (10.0.40.2) — confirmed:**
- ✅ Internal DMZ communication works
- ❌ Cannot initiate connections to Users, Servers, or Management

---

## Wireshark Traffic Analysis

Live traffic was captured on the Router-to-Switch interface and filtered to verify ACL enforcement at the packet level.

### ICMP Filter Analysis
The Wireshark capture confirmed ACL behaviour in real traffic:

- **Users → Servers (non-HTTP):** ICMP echo requests from 10.0.10.2 to 10.0.20.1 returned `Destination unreachable (Communication administratively filtered)` — the router's ACL is blocking and generating the rejection message correctly.
- **Users → Servers (HTTP):** ICMP ping between 10.0.10.2 and 10.0.20.1 succeeded for permitted sessions (seq replies visible in capture).
- **DMZ → Internal:** ICMP from 10.0.40.x to 10.0.10.x returned `administratively filtered` — DMZ policy working.
- **Management ↔ Servers:** ICMP between 10.0.30.x and 10.0.20.x showing normal bidirectional replies — management access functioning as designed.

### HTTP Stream Reconstruction
Wireshark HTTP stream follow (tcp.stream eq 0) confirmed full HTTP transaction:

- **Request:** `GET / HTTP/1.1` from 10.0.10.2 (Users) to 10.0.20.2 (Servers)
- **Response:** `HTTP/1.0 200 OK` — Server: SimpleHTTP/0.6 Python/3.11.6
- **Content:** `<h1> Welcome to the Server<h1>` — server content successfully retrieved
- **802.1Q VLAN tagging:** Confirmed in frame data — traffic correctly traversing VLAN boundaries

This confirms that ACL policy permits HTTP while blocking other protocols — exactly the intended behaviour.

---

## Key Security Concepts Demonstrated

**Network Segmentation** — Dividing a network into zones based on trust level to contain lateral movement after a breach.

**Principle of Least Privilege (network)** — Each zone can only access what it explicitly needs. Default is deny.

**Defence in Depth** — Multiple ACL layers (STAFF_SECURITY_POLICY + STAFF_TO_SERVER_HARDENING) enforce the same control from different directions.

**DMZ Architecture** — Public-facing services isolated so that compromise does not give access to internal infrastructure.

**Traffic Verification** — Every policy was verified at the packet level using Wireshark, not just assumed from configuration.

---

## Lab Environment

- **Simulator:** GNS3 with real Cisco vIOS 15.9 images
- **Router:** Cisco_vIOS_15.9Router-1
- **Switch:** Cisco_vIOS_L2Switch-1  
- **Endpoints:** Alpine Linux VMs (lightweight, one per zone)
- **Web server:** Python SimpleHTTP on port 80 (Servers zone)
- **Capture tool:** Wireshark (live capture on router interface)

---

## Files in This Repository

```
enterprise-network-lab/
├── README.md                    # This file
├── topology/
│   ├── network-diagram.png      # Zone diagram with security annotations
│   └── gns3-topology.gns3      # GNS3 project file (export)
├── configs/
│   ├── router-acl-config.txt   # Full router ACL configuration
│   └── interface-config.txt    # Interface IP assignments
├── captures/
│   └── acl-verification.pcapng # Wireshark capture showing ACL enforcement
└── screenshots/
    ├── acl-output.png           # show access-lists output
    ├── ping-tests.png           # Connectivity verification
    └── http-stream.png          # Wireshark HTTP stream reconstruction
```

---

## What I Learned

Building this lab taught me that network security policy is only as good as its verification. Configuring the ACLs was one step. Proving they work at the packet level in Wireshark was the more important step. In a real environment, untested security controls are assumed controls — and assumed controls fail silently.

The DMZ architecture specifically taught me why the direction of traffic initiation matters as much as the traffic itself. The DMZ server can receive connections. It cannot start them. That asymmetry is the entire security model of a perimeter zone.

---

*Built as part of a cybersecurity specialisation program — network security track toward cloud security engineering.*
