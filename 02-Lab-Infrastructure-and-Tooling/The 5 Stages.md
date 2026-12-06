Ethical hacking follows a structured cycle so testers find and fix security weaknesses safely and methodically—with written permission—before attackers exploit them. Because it's a loop, fixing issues and re-testing keeps security improving over time.

  

### The 5 Stages

- **1. Reconnaissance (Information Gathering)**
    
    - **What it is:** Collecting background info about the target before touching its systems.
        
    - **Passive vs. Active:**
        
        - _Passive:_ Looking at public info without directly interacting with the target (like public records, DNS/WHOIS data, job postings, or leaked info). Harder to detect.
            
        - _Active:_ Directly interacting with the target (like visiting their website or checking public-facing servers). Easier to notice in logs.
            
- **2. Scanning & Enumeration**
    
    - **What it is:** Probing the target to see what systems are alive, which ports/services are open, and what exact details are exposed.
        
    - **Common tools:** **Nmap** (port/service discovery), **Nessus** (vulnerability scanning), **Nikto** (web server checks).
        
    - **Core difference:** _Scanning_ finds open doors and potential flaws; _enumeration_ pulls deeper details like usernames, shares, or exact software versions.
        
- **3. Gaining Access ("Exploitation")**
    
    - **What it is:** Using a discovered weakness (like an unpatched bug, weak password, or misconfiguration) to actually get into a system or application.
        
    - **Core idea:** Moving from _"this might be vulnerable"_ to proving real impact, such as getting a shell, reading restricted data, or elevating privileges.
        
- **4. Maintaining Access**
    
    - **What it is:** Keeping a foothold inside the environment so access isn't lost if a connection drops or a basic fix happens.
        
    - **Core idea:** In ethical testing, this shows how deep an attacker could stay hidden (for example, via persistence mechanisms or test accounts) so defenders know what to hunt for and clean up.
        
- **5. Covering Tracks**
    
    - **What it is:** Hiding signs of activity—like clearing or altering logs, removing temporary files, or blending into normal traffic—so detection is delayed.
        
    - **Core idea:** Real attackers do this to stay undetected longer; ethical hackers note how easily actions blend in or get caught so SOC/blue teams can improve logging and alerts.
    

> _"The five stages of ethical hacking—reconnaissance, scanning and enumeration, gaining access, maintaining access, and covering tracks—show how an attack progresses step by step. In defensive or SOC work, knowing this cycle helps you spot early warning signs during recon and scanning before an attacker reaches exploitation or persistence."_


![[Pasted image 20261206182919.png]]


![[Pasted image 20261206182935.png]]




![[Pasted image 20261206183000.png]]

