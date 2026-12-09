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
    

## 2. Nmap Scan

I started by performing a full TCP port scan with service detection, OS detection, and default NSE scripts.

```
nmap -T4 -p- -A 192.168.1.139
```

### Command Breakdown

|Option|Purpose|
|---|---|
|`nmap`|Network scanning tool|
|`-T4`|Faster scan timing|
|`-p-`|Scan all 65,535 TCP ports|
|`-A`|Enable OS detection, version detection, default scripts, and traceroute|
|`192.168.1.139`|Target IP address|

## 3. Scan Results – Open Ports

I discovered 6 open TCP ports on the target machine.

|Port|Service|Version / Details|
|---|---|---|
|22|SSH|OpenSSH 2.9p2|
|80|HTTP|Apache 1.3.20|
|111|RPCbind|Version 2|
|139|NetBIOS / SMB|Samba smbd|
|443|HTTPS|Apache 1.3.20 / mod_ssl|
|32768|RPC Status|Version 1|

## 4. Service Enumeration and Observations

### Port 22 – SSH

**Detected service:** OpenSSH 2.9p2

Observations:

- The SSH server supports SSHv1.
    
- SSHv1 is an outdated and insecure protocol.
    
- The server exposes RSA1, DSA, and RSA host keys.
    

Security concerns:

- SSHv1 has known security weaknesses.
    
- Older SSH implementations may contain publicly documented vulnerabilities.
    

Next investigation:

- Identify supported SSH authentication methods and protocol details.
    
- Research vulnerabilities associated with this specific version.
    

### Port 80 – HTTP

**Detected service:** Apache 1.3.20  
**Operating system:** Red Hat Linux

Observations:

- The web server is running an old Apache version.
    
- The default Apache test page is displayed.
    
- HTTP TRACE method is enabled.
    

Security concerns:

- Apache 1.3.20 is obsolete.
    
- Older Apache versions may have known vulnerabilities.
    
- TRACE can potentially contribute to Cross-Site Tracing (XST) attacks in vulnerable configurations.
    

Next investigation:

- Enumerate directories and files.
    
- Identify web server configuration weaknesses.
    
- Inspect HTTP headers and available web content.
    

### Port 111 – RPCbind

**Detected service:** RPCbind version 2

Observations:

- RPCbind is used to map RPC program numbers to network services.
    
- The service exposes RPC information.
    
- The scan identified the status service (program 100024).
    

Security concerns:

- Exposed RPC services may reveal information about the system.
    
- Additional RPC services could potentially expose unnecessary attack surface.
    

Next investigation:

- Enumerate available RPC programs.
    
- Identify which RPC services are accessible.
    

### Port 139 – NetBIOS / Samba

**Detected service:** Samba smbd

Observations:

- SMB-related communication is available through NetBIOS.
    
- The workgroup is `MYGROUP`.
    
- NetBIOS name is `KIOPTRIX`.
    

Security concerns:

- Older Samba versions may have known vulnerabilities.
    
- Misconfigured shares may expose sensitive files.
    
- Anonymous access may be permitted.
    

Next investigation:

- Enumerate SMB shares.
    
- Check whether anonymous access is allowed.
    
- Identify the Samba version and configuration.
    

### Port 443 – HTTPS

**Detected service:** Apache 1.3.20 with mod_ssl 2.8.4 and OpenSSL 0.9.6b

Observations:

- HTTPS is enabled.
    
- SSLv2 is supported.
    
- Multiple outdated cipher suites are available.
    
- The SSL certificate is expired (validity: 2009–2010).
    
- The certificate identifies `localhost.localdomain`.
    

Security concerns:

- SSLv2 is obsolete and insecure.
    
- Weak cipher suites may expose encrypted communications.
    
- The expired certificate indicates poor certificate maintenance.
    
- The old OpenSSL version may contain known vulnerabilities.
    

Next investigation:

- Enumerate SSL/TLS configuration.
    
- Identify vulnerabilities associated with the installed mod_ssl and OpenSSL versions.
    

### Port 32768 – RPC Status

**Detected service:** RPC Status version 1

Observations:

- This port is associated with the RPC status service.
    
- It is linked to RPC program 100024.
    
- The service provides information about RPC-related processes.
    

Security concerns:

- Exposing RPC status information may reveal details about active services and system activity.
    

Next investigation:

- Enumerate the service further.
    
- Check whether it exposes useful information without authentication.
    

## 5. Operating System Fingerprinting

Nmap identified the following:

- **Operating System:** Red Hat Linux
    
- **Kernel:** Linux 2.4.x
    
- **Likely Kernel Range:** Linux 2.4.9–2.4.18
    
- **Device Type:** General-purpose machine
    
- **Virtualization:** VMware (based on MAC address prefix)
    

This suggests that the target is running an old Linux environment.

## 6. Important Findings

The scan revealed several potential security weaknesses.

|Finding|Security Impact|
|---|---|
|SSHv1 enabled|Insecure legacy protocol|
|Apache 1.3.20|Outdated web server|
|HTTP TRACE enabled|Potential web security weakness|
|SSLv2 enabled|Insecure encryption protocol|
|Expired SSL certificate|Certificate trust and maintenance issue|
|Old OpenSSL version|Potential known vulnerabilities|
|Samba exposed|Possible SMB misconfiguration or vulnerabilities|
|RPC services exposed|Additional information disclosure and attack surface|

**Important:** These are potential weaknesses identified during reconnaissance. I need further enumeration and validation before confirming actual vulnerabilities.

## 8. Learning Outcome

From this reconnaissance exercise, I learned how to:

- Perform a full TCP port scan using Nmap.
    
- Identify open ports and running services.
    
- Detect software versions and operating system information.
    
- Recognize outdated protocols such as SSHv1 and SSLv2.
    
- Identify potentially vulnerable services for further enumeration.
    
- Build a structured attack-surface overview before vulnerability assessment.
    

**My takeaway:** Reconnaissance is the foundation of penetration testing. Before attempting exploitation, I need to understand what services are running, how they are configured, and which weaknesses can be verified.


---
date: 2026-12-07
target: 192.168.1.139
port: 80
tool: nikto v2.6.1
status: partial (stopped at ~46%, 20 errors)
tags:
  - pentest-notes
  - web-enum
  - nikto
  - kioptrix
---

# Web Enumeration (`http://192.168.1.139:80`) — Nikto

## Scan Summary
* **Command:** `nikto -h http://192.168.1.139`
* **Duration:** `415s` (`17:01:31`–`17:08:26` GMT-5)
* **Result:** `3,324` requests (~46%), `19` items reported, terminated after `20` read errors (`error reading HTTP response`).

## Key Findings
* **Server Stack:** `Apache/1.3.20 (Unix) (Red-Hat/Linux) mod_ssl/2.8.4 OpenSSL/0.9.6b` — legacy build with multiple historical buffer overflow / DoS advisories (`[800018]`, `[800022]`, `[800023]`, `[800132]`).
* **ETag Inode Leak (`CVE-2003-1418`):** `/` leaks inode `34821`, size `2890`, mtime `2001-09-05`.
* **Directories & Indexing (`CWE-548`):** Directory listing found on `/manual/` and `/icons/`; `/usage/` indicates possible Webalizer (`CVE-2001-0835`).
* **HTTP `TRACE`:** Enabled (`GET, HEAD, OPTIONS, TRACE`) — potential XST risk.
* **Headers:** Missing modern headers (`CSP`, `HSTS`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`) — expected given server era; weight risk accurately.

