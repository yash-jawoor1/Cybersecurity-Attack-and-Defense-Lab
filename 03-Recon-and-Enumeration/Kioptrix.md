1. Environment Setup

- **Target:** Downloaded and launched the **Kioptrix Level 1** vulnerable VM in VMware Workstation.
- **Network Configuration:** Placed both **Kali Linux** (attacker) and **Kioptrix** (target) on the same isolated **Host-Only** virtual network (`192.168.1.0/24`) so they share a single Layer 2 broadcast domain.
- **Driver Fix:** Set Kioptrix's virtual network adapter to `vlance` in the `.vmx` file so its legacy Linux 2.4 kernel could initialize `eth0` and pull an IP address.

---

2. Host Discovery (`arp-scan`)

- **Command Run:**
    
    bash
    
    ```
    sudo arp-scan -l
    ```
    
    Use code with caution.
    
- **Result:** Identified Kioptrix at **`192.168.1.139`** (verified by matching its VMware MAC address `00:0c:29:7c:3a:16`) from Kali (`192.168.1.138`).

---

3. Core Concept: How `arp-scan` Works

- **Subnet Calculation (`-l`):** Reads the local interface's IP and subnet mask (`255.255.255.0`) to list all 256 possible IPv4 addresses in the local network.
- **Layer 2 Broadcast (`FF:FF:FF:FF:FF:FF`):** Uses raw sockets (`sudo`) to send ARP broadcast frames to every device on the local switch, asking _"Who has ?"_
- **Mandatory Hardware Reply:** Because devices need IP-to-MAC resolution at Layer 2 to communicate on a LAN, any active host owning a queried IP must reply directly with its MAC address.
- **Why Pentesters Use It:** Operates at Layer 2 (below OS firewalls), reliably discovering live hosts even when Layer 3 ICMP ping probes are blocked. _(Limitation: Only works on the local subnet, as ARP broadcasts do not cross routers.)_


![[Arp-scan.png]]

