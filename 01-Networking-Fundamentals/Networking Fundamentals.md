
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
### Definition & Purpose (The "What" and "Why")

A **MAC (Media Access Control) address** is a built-in hardware ID given to a device's network part (the chip or adapter that connects it to Wi-Fi or Ethernet).

  - **What it does:** It identifies a specific network connection on a **local network** (like your home Wi-Fi or an office cable network) at **Layer 2 (the Data Link layer)**.
    
- **Why we need it:** An **IP address** helps find a device across different networks (like across the internet), while a **MAC address** helps deliver data locally from one device to the very next device on the same network—like a street name or apartment number once you reach the right building.
    
    ### Example

A typical MAC address looks like this:

`00:1A:3F:F1:4C:C6`  

It has **48 bits** (6 pairs of hexadecimal characters: `0-9` and `A-F`).  

- **First half (`00:1A:3F`):** Called the **OUI** (Organizationally Unique Identifier). It shows **who made** the network hardware (assigned by the IEEE to hardware makers).
    
- **Second half (`F1:4C:C6`):** Identifies that **specific network interface** made by that company.    

_(Note: Most modern phones and laptops also use a **random or temporary MAC address** on Wi-Fi so public networks cannot easily track them over time.)_

### Core Mechanism / Architecture (How It Works Under the Hood)

1. **Data is packed into a "frame":** When your device sends data on a local network, it wraps the message in a Layer 2 frame that includes **your MAC address** (source) and **the next device's MAC address** (destination—often your router or another device on the same network).
    
2. **Switches learn MAC addresses:** A network switch watches which MAC address sends data into which cable/port. It saves that in a **MAC address table** so it knows where to send future frames without bothering every other device.
    
3. **ARP connects IP to MAC:** On IPv4 networks, your device might know a target's **IP address**, but not its **MAC address**. It uses **ARP (Address Resolution Protocol)** to ask on the local network: _"Who has this IP? Tell me your MAC address."_
    
4. **Routers swap MAC addresses at each hop:** When data goes to another network (like a website on the internet), the frame goes to your **router** first. The router removes the old Layer 2 frame, creates a new one with **its own MAC address** as the sender, and sets **the next hop's MAC address** as the receiver. Your original MAC address does not travel across the internet.
   
   
## TCP (Transmission Control Protocol)

### Definition & Purpose (The "What" and "Why")

**TCP** is a **Layer 4 (Transport layer)** protocol that sends data reliably and in the exact right order between two devices.  

- **What it does:** It establishes a connection first, tracks every piece of data sent, checks for errors, and resends anything that gets lost.
    
- **Why we need it:** Networks can drop packets or deliver them out of order. When loading a web page, downloading a file, or sending an email, a single missing byte can break the file or message.   

### Example

- **Web browsing (HTTPS), file transfers (SFTP), and email (IMAP/SMTP):** If part of a webpage image packet drops on the network, TCP asks for that missing piece again so the page finishes cleanly instead of showing broken or scrambled data.
    

### Core Mechanism / Architecture (How It Works Under the Hood)

1. **Connection setup:** Two devices complete a handshake first so both know the connection is active and ready.
    
2. **Segmentation & sequence numbers:** TCP splits big data into smaller **segments** and numbers each byte (`SEQ`) so the receiver can put them back in order.
    
3. **Acknowledgments & retransmissions:** The receiver sends back `ACK` messages confirming what arrived. If the sender's timer expires before an `ACK` arrives, TCP assumes the segment was lost and **retransmits** it.
    
4. **Flow & congestion control:** TCP adjusts sending speed so it does not overwhelm a slow receiver or a crowded network link, then closes the connection cleanly when finished.
    

## UDP (User Datagram Protocol)

### Definition & Purpose (The "What" and "Why")

**UDP** is a **Layer 4 (Transport layer)** protocol that sends independent messages (**datagrams**) quickly without setting up a connection or guaranteeing delivery.

  

- **What it does:** It wraps data with source and destination **ports** plus a basic checksum and fires it off immediately.
    
- **Why we need it:** Waiting for acknowledgments and resending old data adds delay (**latency**). For real-time or lightweight traffic, speed matters more than recovering a lost packet from a second ago.
    

### Example

- **Live video/voice calls, online multiplayer games, and DNS lookups:** In a live voice call, if a tiny audio packet drops, skipping it and playing the next moment is much better than freezing the call for half a second to fetch old audio.
    

### Core Mechanism / Architecture (How It Works Under the Hood)

1. **Connectionless send:** The sender simply sends UDP datagrams to the target IP and port—no handshake happens first.
    
2. **Minimal header:** UDP uses a tiny header (8 bytes) with just source port, destination port, length, and checksum, keeping overhead low.
    
3. **Best-effort delivery:** The sender does not wait for `ACK`s, does not track packet order on its own, and does not resend lost datagrams.
    
4. **Application handles the rest:** If reliability or ordering is needed over UDP (such as in QUIC), the application or upper protocol handles it rather than UDP itself.
    

## Three-Way Handshake

### Definition & Purpose (The "What" and "Why")

The **three-way handshake** is the three-step startup process TCP uses to open a connection between a **client** and a **server** before sending application data.

- **What it does:** Both sides agree to talk, verify the other side is reachable, and pick starting **sequence numbers** for tracking data.
    
- **Why we need it:** A one-way message does not prove both sides can send and receive cleanly. Three steps confirm bidirectional reachability and sync sequence numbers safely.
    
    ![[Pasted image 20261205150040.png]]

### Example

- **Opening a website or SSH session:** Before your browser sends an HTTP request or your terminal starts an interactive shell, it runs `SYN` → `SYN-ACK` → `ACK` to establish the TCP session.
    

### Core Mechanism / Architecture (How It Works Under the Hood)

1. **SYN (Synchronize):** The client sends a TCP packet with the `SYN` flag set and its initial sequence number (`ISN_c`) to ask to connect.
    
2. **SYN-ACK (Synchronize-Acknowledge):** If the server's target port is open and ready, it replies with both `SYN` and `ACK` flags set—acknowledging the client's `SYN` (`ACK = ISN_c + 1`) and sharing its own initial sequence number (`ISN_s`).
    
3. **ACK (Acknowledge):** The client sends back an `ACK` packet (`ACK = ISN_s + 1`). The connection is now `ESTABLISHED`, and data transfer can begin.
   
   
   
   ![[Pasted image 20261205153739.png]]
   
   
   **Common Ports and Protocols**

- **TCP**
    
    - FTP (21)
        
    - SSH (22)
        
    - Telnet (23)
        
    - SMTP (25)
        
    - DNS (53)
        
    - HTTP (80) / HTTPS (443)
        
    - POP3 (110)
        
    - SMB (139 + 445)
        
    - IMAP (143)
        
- **UDP**
    
    - DNS (53)
        
    - DHCP (67, 68)
        
    - TFTP (69)
        
    - SNMP (161)
      
      
      
      
      
      
      
  

**OSI Model**

### 1. What

The **OSI (Open Systems Interconnection) model** is a **7-layer conceptual framework** that breaks down how data moves from one application on a device to another application across a network:

  

- **Layers 1–2 (Physical & Data Link):** Raw signals/cables (`Cat6`, Wi-Fi) and local hop delivery using **MAC addresses** and switches on the same network segment.
    
- **Layer 3 (Network):** Logical addressing and routing between different networks using **IP addresses** and routers.
    
- **Layer 4 (Transport):** End-to-end delivery, reliability/ordering (`TCP`) vs. speed (`UDP`), and **ports** to reach the right process.
    
- **Layers 5–7 (Session, Presentation, Application):** Managing sessions/dialogs, formatting/encoding/encryption (`JPEG`, `TLS`), and user/app protocols (`HTTP`, `SMTP`, `DNS`).
    

### 2. Why

- **Common language across vendors:** A network card, switch, router, firewall, and web app can be built by completely different companies and still work together because each layer has a clear job.
    
- **Fast root-cause isolation:** When something breaks—or gets attacked—you don't guess randomly. You check layer by layer: _Is the link/cable up (L1–L2)? Can I route to the IP (L3)? Is the port open/unblocked (L4)? Or is the app/TLS/HTTP failing (L5–L7)?_
    
- **Clearer security boundaries:** Firewalls, IDS/IPS, proxies, and WAFs operate at different layers, so knowing the layer tells you _where_ a control applies and _what_ it can see.
    

### 3. Example (Opening a Website in Your Browser)

Suppose you open `[https://example.com](https://example.com)`:

  

- **Layer 7–5:** Your browser prepares an **HTTPS** request (app protocol + encryption/formatting + session state).
    
- **Layer 4:** **TCP** splits it into segments and attaches **Destination Port `443`** plus a temporary **source port**.
    
- **Layer 3:** **IP** adds your source IP and `example.com`'s destination IP so routers can forward packets across networks.
    
- **Layer 2–1:** **Ethernet/Wi-Fi** wraps the packet in a **frame** with **MAC addresses** (starting with your local gateway/router's MAC) and sends it out as electrical/optical/radio signals.
    

### 4. Architecture (How Data Flows & Wraps)

Plaintext

```
  SENDER                                                   RECEIVER
[App / L7–L5]  Data                                     [App / L7–L5]
      │                                                         ▲
      ▼  + Transport Header (TCP/UDP + Ports)                 │ - Strip L4
[Transport / L4] Segment / Datagram                     [Transport / L4]
      │                                                         ▲
      ▼  + Network Header (IP Addresses)                      │ - Strip L3
 [Network / L3]  Packet                                   [Network / L3]
      │                                                         ▲
      ▼  + Data Link Header & Trailer (MAC Addresses)         │ - Strip L2
[Data Link / L2] Frame                                   [Data Link / L2]
      │                                                         ▲
      ▼  Bits (Cable / Signal)                                │ - Read Bits
 [Physical / L1] ═══════════════════════►                [Physical / L1]
```

- **Going down = Encapsulation:** Each layer wraps the payload from above in its own header (and sometimes trailer) before passing it down.
    
- **Going up = Decapsulation:** Each layer on the receiving host reads and strips its own header until the clean data reaches the application.
    

> _"I use the OSI model mainly as a troubleshooting and architecture map—wrapping data goes down from app logic and ports to IP routing and MAC frames/signals on the wire, and when a connection fails, checking layers bottom-up or top-down quickly shows whether the issue is link, routing, port/firewall, or application."_
> 


***Subnetting is the process of dividing a network into smaller subnetworks called subnets. It allows for more efficient use of IP addresses and facilitates network management and routing. Subnetting is commonly used in IPv4 networks.***

Subnetting involves borrowing bits from the host portion of an IP address to create a subnet identifier. By doing this, a network can be divided into multiple subnets, each with its own range of IP addresses.

CIDR (Classless Inter-Domain Routing) notation is a method used to represent IP addresses and their corresponding subnet masks. It specifies the network prefix length, which indicates the number of bits used for the network portion of the IP address. CIDR notation is expressed by appending a forward slash (/) followed by the prefix length to the IP address.

