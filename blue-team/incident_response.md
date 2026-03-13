# 🔵 Incident Response Cheatsheet

> IR phases, key actions, and analyst workflows based on real SOC experience and BTL1 certification.

---

## IR Framework — PICERL

| Phase | Key Actions |
|-------|-------------|
| **P**reparation | Runbooks ready, tools deployed, contacts defined |
| **I**dentification | Detect & confirm the incident, determine scope |
| **C**ontainment | Isolate affected systems, block IOCs at perimeter |
| **E**radication | Remove malware, patch vulnerability, reset credentials |
| **R**ecovery | Restore systems, monitor for re-infection |
| **L**essons Learned | Post-incident report, update detection rules |

---

## Phase 1 — Identification Checklist

- [ ] Confirm alert is not a false positive
- [ ] Identify affected hosts, users, and accounts
- [ ] Determine first timestamp of malicious activity
- [ ] Check for lateral movement from initial host
- [ ] Classify incident type (see below)
- [ ] Assign severity level (Critical / High / Medium / Low)
- [ ] Open incident ticket and document timeline

### Incident Classification

| Type | Examples |
|------|---------|
| Malware | Ransomware, RAT, dropper, cryptominer |
| Phishing | Credential harvesting, malicious attachment |
| Brute Force | Password spray, credential stuffing |
| Insider Threat | Data theft, policy violation |
| Data Exfiltration | Large outbound transfer, cloud upload |
| Lateral Movement | Pass-the-hash, RDP abuse, WMI execution |
| C2 Communication | Beacon traffic, DNS tunnelling |

---

## Phase 2 — Containment Quick Actions

```bash
# Isolate host (Windows — disable network adapter)
netsh interface set interface "Ethernet" admin=disable

# Block IP at firewall (Linux iptables)
iptables -A INPUT -s MALICIOUS_IP -j DROP
iptables -A OUTPUT -d MALICIOUS_IP -j DROP

# Disable AD account immediately
Disable-ADAccount -Identity username

# Kill malicious process
taskkill /PID 1234 /F          # Windows
kill -9 1234                    # Linux
```

---

## Phase 3 — Evidence Collection

```bash
# Windows: capture running processes
Get-Process | Export-Csv processes.csv
tasklist /v > processes.txt

# Network connections
netstat -anob > netstat.txt          # Windows
ss -antp > connections.txt           # Linux

# Recent logins
Get-EventLog -LogName Security -InstanceId 4624 -Newest 100
last -n 50                           # Linux

# Scheduled tasks (persistence check)
schtasks /query /fo LIST /v > tasks.txt
crontab -l; cat /etc/cron* 2>/dev/null

# Prefetch / recently run executables (Windows)
Get-ChildItem C:\Windows\Prefetch | Sort LastWriteTime -Descending | Select -First 20
```

---

## Key Windows Event IDs

| Event ID | Description | Why It Matters |
|----------|-------------|----------------|
| 4624 | Successful login | Baseline / lateral movement |
| 4625 | Failed login | Brute force detection |
| 4648 | Login with explicit credentials | Pass-the-hash indicator |
| 4688 | Process creation | Malicious execution |
| 4698 | Scheduled task created | Persistence |
| 4720 | User account created | Backdoor account |
| 4732 | User added to security group | Privilege escalation |
| 7045 | New service installed | Malware persistence |
| 1102 | Audit log cleared | Anti-forensics |

---

## IOC Types & Collection

| IOC Type | Example | Where to Find |
|----------|---------|---------------|
| IP Address | 192.168.1.50 | Firewall, proxy, SIEM |
| Domain | evil.com | DNS logs, proxy |
| URL | evil.com/payload.exe | Proxy, EDR |
| File Hash (MD5/SHA256) | d41d8cd98f00b204... | EDR, AV, sandbox |
| Email address | attacker@evil.com | Mail gateway |
| Registry key | HKCU\...\Run\malware | EDR, registry audit |
| Mutex | Global\MalwareMutex | Memory analysis |

---

## Communication Template (Client Notification)

```
Subject: Security Incident Notification — [CLIENT] — [SEVERITY] — [DATE]

Dear [Client Contact],

We are writing to notify you of a security incident affecting your environment.

Incident ID: INC-YYYYMMDD-XXXX
Severity: HIGH
Type: [Incident Type]
Detected: [Date/Time]
Affected Asset(s): [hostname / IP]

Summary:
[2-3 sentence description of what happened]

Actions Taken:
- [Containment action 1]
- [Containment action 2]

Next Steps:
- [What analyst will do next]
- Expected update: [Time]

Please do not hesitate to contact us if you have questions.

Regards,
[Your name] — SOC Analyst
```

---

## 🔗 Useful Tools

| Tool | Use |
|------|-----|
| [VirusTotal](https://virustotal.com) | IOC reputation |
| [AbuseIPDB](https://abuseipdb.com) | IP reputation |
| [Shodan](https://shodan.io) | External exposure |
| [MXToolbox](https://mxtoolbox.com) | Email/DNS analysis |
| [CyberChef](https://gchq.github.io/CyberChef/) | Decode/deobfuscate |
| [ANY.RUN](https://any.run) | Interactive malware sandbox |
| [Talos Intelligence](https://talosintelligence.com) | Cisco threat intel |
