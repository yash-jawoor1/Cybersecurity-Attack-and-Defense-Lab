
![[Pasted image 20261205132542.png]]

**1. IP Addressing: Core Mechanics**

- **Definition:** A Layer 3 logical identifier used by routers to forward packets across different networks. Unlike a MAC address (Layer 2 physical hardware ID), an IP address is hierarchical and changes based on network location.
- **Anatomy of an IPv4 Address:** A 32-bit binary number split into four 8-bit octets, divided into two parts by the **Subnet Mask**:
    - **Network Portion:** Identifies the specific subnet (shared by all devices on that LAN).
    - **Host Portion:** Uniquely identifies the specific device on that subnet.
- **CIDR (Classless Inter-Domain Routing):** Replaces rigid legacy classes (A, B, C) with variable-length subnet masking (VLSM). A `/24` means the first 24 bits are the Network ID (`255.255.255.0`), leaving 8 bits for hosts (2⁸ - 2 = 254 usable hosts).

**IP Address Reference Table**

|Category|Range / Format|Routing Behavior & Purpose|
|---|---|---|
|**Public IPv4**|Any valid IP outside reserved ranges|Globally unique; routable across the public internet; assigned by ISPs/IANA.|
|**Private IPv4 (RFC 1918)**|`10.0.0.0/8`  <br>`172.16.0.0/12`  <br>`192.168.0.0/16`|Non-routable on the public internet; dropped by ISP routers; used inside LANs.|
|**Loopback**|`127.0.0.0/8` (`127.0.0.1`)|Never leaves the host; tests the local TCP/IP network stack.|
|**APIPA (Link-Local)**|`169.254.0.0/16`|Auto-assigned by the OS when a DHCP server is unreachable; local segment only.|
|**Network ID**|All host bits = `0` (e.g., `.0` in `/24`)|Identifies the subnet itself in routing tables; cannot be assigned to a host.|
|**Broadcast Address**|All host bits = `1` (e.g., `.255` in `/24`)|Delivers a packet to every host on that local subnet simultaneously.|

**Public vs. Private IP**

> _"Public IPs are globally unique and routable across the internet, whereas RFC 1918 private IPs are reused across millions of internal networks and are dropped by internet edge routers. Because private IPs cannot route externally, edge devices use NAT to bridge private LANs to the public internet."_
> 
> 
> **Public IPv4 addresses** do not sit in one single continuous block—they are **every valid IPv4 address outside the private and special-purpose reserved ranges** (across legacy Classes A, B, and C).

Here is the exact **Public IPv4 Address Range Table** by legacy class, showing which addresses are **Public** vs. **Private/Reserved**:

Public IPv4 Address Ranges (By Class)

|Legacy Class|Full Range|Public IPv4 Ranges|Excluded Private / Reserved Ranges|
|---|---|---|---|
|**Class A** (`/8`)|`1.0.0.0` – `126.255.255.255`|`1.0.0.0` – `9.255.255.255`  <br>`11.0.0.0` – `100.63.255.255`  <br>`100.128.0.0` – `126.255.255.255`|`0.0.0.0/8` (Default/This network)  <br>`10.0.0.0/8` (Private RFC 1918)  <br>`100.64.0.0/10` (CGNAT)  <br>`127.0.0.0/8` (Loopback)|
|**Class B** (`/16`)|`128.0.0.0` – `191.255.255.255`|`128.0.0.0` – `169.253.255.255`  <br>`169.255.0.0` – `172.15.255.255`  <br>`172.32.0.0` – `191.255.255.255`|`169.254.0.0/16` (APIPA / Link-local)  <br>`172.16.0.0/12` (Private RFC 1918)|
|**Class C** (`/24`)|`192.0.0.0` – `223.255.255.255`|`192.0.0.0` – `192.167.255.255`  <br>`192.169.0.0` – `223.255.255.255`|`192.168.0.0/16` (Private RFC 1918)  <br>_(plus small test/doc blocks like `192.0.2.0/24`)_|
|**Class D & E**|`224.0.0.0` – `255.255.255.255`|**None**|`224.0.0.0/4` (Multicast)  <br>`240.0.0.0/4` (Reserved / Experimental)|

Key Interview Takeaway

> _"Public IPv4 addresses span from `1.0.0.0` to `223.255.255.255`, excluding the RFC 1918 private blocks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) and special-use ranges like `127.0.0.0/8` (loopback), `169.254.0.0/16` (APIPA), and `100.64.0.0/10` (CGNAT)."_

---

**2. NAT (Network Address Translation): Core Mechanics**

- **Definition:** A packet-modification process performed by a Layer 3/4 gateway (router or firewall) that rewrites IP addresses—and optionally TCP/UDP port numbers—inside packet headers while in transit.
- **Why It Exists:** Solves **IPv4 address exhaustion** by allowing thousands of private hosts to share a single public IP, while obscuring internal network topology from external hosts.

**Step-by-Step Packet Flow (Outbound & Inbound)**

1. **Outbound (Source NAT / SNAT):** Internal host (`192.168.1.10:50000`) sends a packet to a web server (`8.8.8.8:443`).
2. **Header Rewrite:** The router replaces the **Source IP** (`192.168.1.10`) with its public interface IP (`203.0.113.5`), assigns a unique **Source Port** (`61001`), and recalculates the Layer 3 (IP) and Layer 4 (TCP/UDP) header checksums.
3. **State Table Entry:** The router writes `192.168.1.10:50000 <-> 203.0.113.5:61001` into its **NAT Translation Table**.
4. **Inbound Return (Destination NAT / DNAT):** The web server replies to `203.0.113.5:61001`. The router looks up port `61001` in its NAT table, rewrites the **Destination IP/Port** back to `192.168.1.10:50000`, recalculates checksums, and forwards the packet internally.

**NAT Types Comparison Table**

|Type|Translation Ratio|OSI Layer|Mechanism|Production Use Case|
|---|---|---|---|---|
|**Static NAT**|1-to-1|Layer 3|Fixed permanent mapping between one private IP and one public IP.|Publishing internal servers (web, mail, VPN) to the internet.|
|**Dynamic NAT**|Many-to-Many|Layer 3|Dynamically leases an available public IP from a configured pool; drops traffic if the pool is exhausted.|Enterprises with a block of public IPs needing temporary external access.|
|**PAT (NAT Overload)**|Many-to-1|Layer 3 & 4|Multiplexes thousands of private IPs onto **one** public IP by tracking unique TCP/UDP source ports (up to ~65,535 ports per IP).|Standard home routers, enterprise edge firewalls, Cloud NAT gateways.|

---

**3**. **Notes**

- **NAT vs. Firewall:** NAT is **not** a firewall. While it drops unsolicited inbound packets by default (because no matching state exists in the NAT table), it does not inspect payloads for malicious traffic.
- **NAT Breakage & Fixes:** NAT breaks protocols that embed IP addresses inside the Layer 7 payload (like **SIP**, **FTP**, and **IPsec**). This requires **Application Layer Gateways (ALG)** to inspect/rewrite payloads or **NAT Traversal (NAT-T)** to encapsulate traffic in UDP (e.g., UDP port 4500 for IPsec).
- **IPv6 Impact:** IPv6 provides 2¹²⁸ addresses, eliminating the need for NAT for address conservation. End-to-end reachability is restored, and security relies strictly on stateful firewalls rather than NAT obscurity.

**MAC (Media Access Control) address**

A **MAC (Media Access Control) address** is a hardware-level identifier assigned to a **network interface controller** (NIC—the physical or virtual chip/adapter that connects a device to a network). It operates at **Layer 2 (Data Link layer)** of the OSI model and identifies a specific interface on a **local network segment** (such as an Ethernet LAN or Wi-Fi subnet).

![[Pasted image 20261205144948.png]]
