# 📚 Security Cheatsheets

Personal reference sheets for **Penetration Testing**, **Blue Team / SOC operations**, and **CTF methodology** — compiled from real work experience, certifications (Security+, eJPTv2, BTL1), and CTF practice on TryHackMe and HackTheBox.

> These are living documents. Updated regularly as I learn new techniques.

---

## 📂 Contents

### 🔴 Pentest
| Cheatsheet | Topics |
|------------|--------|
| [Reconnaissance](pentest/recon.md) | Nmap, OSINT, passive recon |
| [Web Application](pentest/web_app.md) | SQLi, XSS, IDOR, BurpSuite |
| [Network Exploitation](pentest/network.md) | Metasploit, SMB, RDP, pivoting |
| [Privilege Escalation](pentest/privesc.md) | Linux & Windows privesc |
| [Post Exploitation](pentest/post_exploitation.md) | Persistence, lateral movement, loot |

### 🔵 Blue Team / SOC
| Cheatsheet | Topics |
|------------|--------|
| [Alert Triage](blue-team/alert_triage.md) | First-pass triage workflow |
| [Incident Response](blue-team/incident_response.md) | IR phases, PICERL framework |
| [Log Analysis](blue-team/log_analysis.md) | Windows events, Syslog, key event IDs |
| [Threat Intelligence](blue-team/threat_intel.md) | IOC types, OpenCTI, MISP |
| [MITRE ATT&CK Quick Ref](blue-team/mitre_quick_ref.md) | Most common techniques & detection |

### 🏁 CTF Methodology
| Cheatsheet | Topics |
|------------|--------|
| [CTF Quick Start](ctf-methodology/quick_start.md) | First steps on any CTF machine |
| [Enumeration](ctf-methodology/enumeration.md) | Port scans, service enum, web fuzzing |
| [Linux PrivEsc](ctf-methodology/linux_privesc.md) | SUID, cron, sudo, kernel exploits |
| [Windows PrivEsc](ctf-methodology/windows_privesc.md) | Token impersonation, unquoted paths |
| [Useful Commands](ctf-methodology/commands.md) | One-liners I use constantly |

---

## 🧠 Certifications These Are Based On

- **CompTIA Security+** — Foundations, threats, network security
- **eJPTv2 (INE)** — Practical penetration testing methodology
- **BTL1 (Security Blue Team)** — SOC operations, DFIR, threat intelligence
- **Master in Cybersecurity (UNIR)** — Advanced topics

---

## ⚠️ Disclaimer

These notes are for **authorised security testing and educational purposes only**. Never use offensive techniques without explicit written permission from the system owner.
