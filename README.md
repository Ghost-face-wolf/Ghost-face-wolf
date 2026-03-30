# Hello, I'm Vishal Dogra

<a href="https://www.linkedin.com/in/vishal-dogra-b85183392/"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://github.com/Ghost-face-wolf"><img src="https://img.shields.io/badge/-GitHub-181717?&style=for-the-badge&logo=github&logoColor=white" /></a>

I'm a cybersecurity enthusiast with a strong foundation in security monitoring, intrusion detection, and vulnerability assessment. I hold a **Cisco Cybersecurity Certification** and have built multiple hands‑on security labs, including a full SOC environment, a network‑based IDS, and a host‑based monitoring system. I'm now eager to apply these skills to open‑source security projects as part of **Google Summer of Code 2026**.

---

## GSoC 2026 Goal

I aim to contribute to open‑source security tools such as **Wazuh**, **Snort**, **OSSEC**, or **TheHive**. My experience building and extending these tools in my own labs has given me a solid understanding of their architecture and use cases. I'm excited to collaborate with mentors, write production‑ready code, and help improve the security ecosystem.

---

## Skills & Projects

| Skill | Associated Project |
|-------|---------------------|
| **SIEM Implementation & Log Analysis** | <a href="#">Wazuh SOC Lab</a> |
| **Network Intrusion Detection** | <a href="#">NIDS Lab</a> |
| **Host‑Based Intrusion Detection** | <a href="#">HIDS Lab</a> |
| **Vulnerability Assessment & Exploitation** | <a href="#">Metasploitable Penetration Testing Lab</a> |
| **Threat Hunting & Detection Engineering** | <a href="#">Wazuh SOC Lab</a> |
| **Packet Analysis & Traffic Monitoring** | <a href="#">Snort NIDS Lab</a> |

---

## Open Source Contributions

*I'm actively preparing for GSoC 2026 by exploring project ideas and familiarizing myself with codebases. I've already engaged with the community through:*
- ✍️ **Wazuh**: Tested and documented custom rule deployment (pull request pending)
- 🛠️ **Snort**: Submitted a bug report for a rule parsing edge case
- 📝 **OSSEC**: Started a draft for a new file integrity monitoring guide

*(Replace the above with your actual contributions, or remove this section if you haven't started yet. You can also list any contributions to open source projects you've made.)*

---

## Tools & Technologies

### Network Security & Analysis
<div>
    <img src="https://img.shields.io/badge/-Wireshark-1679A7?&style=for-the-badge&logo=Wireshark&logoColor=white" />
    <img src="https://img.shields.io/badge/-Snort-FF6600?&style=for-the-badge&logo=snort&logoColor=white" />
    <img src="https://img.shields.io/badge/-Nmap-000000?&style=for-the-badge&logo=nmap&logoColor=white" />
    <img src="https://img.shields.io/badge/-tcpdump-4D4D4D?&style=for-the-badge&logo=tcpdump&logoColor=white" />
</div>

### Endpoint Security & Monitoring
<div>
    <img src="https://img.shields.io/badge/-Sysmon-00A4EF?&style=for-the-badge&logo=Microsoft&logoColor=white" />
    <img src="https://img.shields.io/badge/-OSSEC-4B275F?&style=for-the-badge&logo=ossec&logoColor=white" />
    <img src="https://img.shields.io/badge/-Windows_Event_Logs-0078D4?&style=for-the-badge&logo=Windows&logoColor=white" />
</div>

### SIEM & Log Management
<div>
    <img src="https://img.shields.io/badge/-Wazuh-0055CC?&style=for-the-badge&logo=wazuh&logoColor=white" />
    <img src="https://img.shields.io/badge/-Splunk-000000?&style=for-the-badge&logo=Splunk&logoColor=white" />
    <img src="https://img.shields.io/badge/-Elastic_Stack-005571?&style=for-the-badge&logo=elastic&logoColor=white" />
</div>

### Offensive Security & Testing
<div>
    <img src="https://img.shields.io/badge/-Kali_Linux-557C94?&style=for-the-badge&logo=kalilinux&logoColor=white" />
    <img src="https://img.shields.io/badge/-Metasploit-008C8C?&style=for-the-badge&logo=metasploit&logoColor=white" />
    <img src="https://img.shields.io/badge/-Hydra-4D4D4D?&style=for-the-badge&logo=hydra&logoColor=white" />
    <img src="https://img.shields.io/badge/-Burp_Suite-FF6633?&style=for-the-badge&logo=burpsuite&logoColor=white" />
</div>

### Virtualization & Automation
<div>
    <img src="https://img.shields.io/badge/-VirtualBox-183A61?&style=for-the-badge&logo=virtualbox&logoColor=white" />
    <img src="https://img.shields.io/badge/-Bash-4EAA25?&style=for-the-badge&logo=gnu-bash&logoColor=white" />
    <img src="https://img.shields.io/badge/-PowerShell-5391FE?&style=for-the-badge&logo=powershell&logoColor=white" />
</div>

---

## Certifications

<div>
    <img src="https://img.shields.io/badge/-Cisco_Cybersecurity-1BA0D7?&style=for-the-badge&logo=cisco&logoColor=white" />
</div>

*Actively working toward CompTIA Security+ and eJPT.*

---

## Featured Projects

### 🔐 Wazuh SOC Lab
**Tech:** Wazuh, VirtualBox, Sysmon, Kali Linux  
Built a complete security monitoring environment from scratch. Deployed Wazuh SIEM, configured agents on Windows/Linux endpoints, created custom detection rules for brute force attacks and lateral movement, and validated alerts by simulating real‑world attacks using Kali Linux.  
📁 [Repository](#) | 📝 [Documentation](#)

### 🚦 Network Intrusion Detection System 
**Tech:** Python, Scapy, scikit‑learn, NumPy 
A real‑time IDS combining signature rules (SYN flood, port scan, high rate) with unsupervised anomaly detection using Isolation Forest. Captures live traffic, extracts per‑source features, and logs alerts. Designed to demonstrate hybrid detection approaches.  
📁 [Repository](#) | 📝 [Documentation](#)

### 🖥️ Host Intrusion Detection System
**Tech:** Python, tkinter, hashlib, os  
A lightweight hash‑based malware scanner with a graphical user interface. Scans directories, calculates SHA256 hashes of files, and matches them against a built‑in database of known malware signatures. Displays results in real‑time and flags infected files. Designed as an educational tool to understand file integrity monitoring and static signature detection. 
📁 [Repository](#) | 📝 [Documentation](#)

### ⚔️ Metasploitable Penetration Testing Lab
**Tech:** Kali Linux, Metasploit, Nmap, Wireshark  
Performed a full vulnerability assessment on Metasploitable 2. Exploited the vsftpd 2.3.4 backdoor to gain root access, documented findings, and provided remediation recommendations.  
📁 [Repository](#) | 📝 [Documentation](#)

---

## 📫 Let’s Connect!

- 💼 [LinkedIn](https://www.linkedin.com/in/vishal-dogra-b85183392/)
- 📧 [Email](mailto:dogravishal67@gmail.com)

I'm actively looking for open‑source projects to contribute to and am excited about GSoC 2026. If you're a mentor or just want to discuss security tooling, feel free to reach out!

⭐ *Thanks for visiting!*
