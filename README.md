# Cybersecurity Attack & Defense Lab

A structured technical knowledge base documenting adversary simulation, attack mechanics, network/endpoint telemetry, and defensive detection strategies across enterprise environments.

## Purpose
Effective incident detection and threat hunting require understanding how attacks execute under the hood. Every topic in this repository follows a **Purple Team methodology**:
1. **Attack Mechanics:** How the vulnerability or technique operates at the protocol, OS, or application layer.
2. **Lab Reproduction:** Practical execution in isolated virtual environments (Kali Linux, Windows Server/Active Directory, vulnerable targets).
3. **Detection & Telemetry:** Observable indicators across Windows Event Logs, Sysmon, network traffic, and SIEM queries.
4. **Mitigation & Hardening:** Concrete controls to prevent or contain the attack path.

---

## Repository Structure

| Directory | Focus Areas |
| :--- | :--- |
| **`01-Networking-Fundamentals/`** | TCP/UDP internals, packet analysis, subnetting, common protocols, and traffic baselines |
| **`02-Recon-and-Enumeration/`** | Passive OSINT, active scanning (Nmap), SMB/HTTP/SSH service enumeration, and vulnerability discovery |
| **`03-Active-Directory-Security/`** | LLMNR/NBT-NS poisoning, SMB relay, BloodHound enumeration, Kerberoasting, Pass-the-Hash/Ticket, DCSync, and Golden Ticket defenses |
| **`04-Post-Exploitation-and-Pivoting/`** | Reverse/bind shells, lateral movement, tunneling/pivoting, and persistence mechanisms |
| **`05-Web-Application-Security/`** | SQL injection, XSS, command injection, authentication bypass, XXE, IDOR, and WAF/log indicators |
| **`06-Lab-Walkthroughs/`** | End-to-end attack-and-defense case studies, root-cause analysis, and remediation summaries |

---

## Standard Note Format
Each technical entry follows a consistent structure:
- **MITRE ATT&CK Mapping & Category**
- **How It Works (Mechanics)**
- **Lab Execution & Commands**
- **Detection Telemetry (Logs / SIEM / Network)**
- **Mitigation & Hardening**

---

## Environment & Tooling
- **Virtualization & Networks:** VMware Workstation, VirtualBox, pfSense
- **Adversary & Enumeration Tools:** Kali Linux, Nmap, Impacket, Responder, BloodHound, Burp Suite, Metasploit
- **Defensive & Telemetry Stack:** Windows Event Logs, Sysmon, Wazuh SIEM, Splunk, Microsoft Sentinel, Suricata IDS/IPS, Wireshark
