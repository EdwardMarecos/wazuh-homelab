# wazuh-homelab

A personal cybersecurity homelab where I simulate real attacks against a monitored Windows 10 endpoint, analyze the SIEM output, and document findings.

I'm a recent Computer Science graduate building hands-on experience in threat detection and incident analysis while working toward a SOC analyst role. Each folder in this repo is a complete attack session — kill chain breakdown, Wazuh alert analysis, and a full incident report.

---

## Environment

| Component | Details |
|---|---|
| **Host** | Windows 11 — runs VirtualBox and Wazuh Manager |
| **Victim VM** | Windows 10 — Wazuh agent + Sysmon64 installed |
| **Attacker VM** | Kali Linux — offensive tooling |
| **SIEM** | Wazuh (self-hosted, open source) |
| **Monitoring** | Sysmon event logging forwarded to Wazuh |

All IP addresses in session documentation are masked. No real systems or networks are involved.

---

## Sessions

### 01 — Metasploit Reverse Shell
**Date:** 2026-03-12

Simulated a full exploitation chain using Metasploit against the monitored Windows 10 VM. Generated a malicious payload with msfvenom, bypassed Windows Defender via Group Policy Editor, delivered and executed the payload, and established an interactive reverse Meterpreter shell. Post-exploitation enumeration was conducted via the active C2 channel.

**Tools:** nmap, msfvenom, msfconsole, python3 http.server  
**Result:** Meterpreter session obtained. Standard user access.  
**Detection rate:** 3 of 5 kill chain phases detected (60%)

**Key findings:**
- Wazuh's built-in Sysmon rules caught Meterpreter process injection at Level 12 with no custom configuration required
- The active C2 channel was completely invisible to the SIEM — Sysmon Event ID 3 (NetworkConnect) was not enabled
- Windows Defender blocked both a raw and an encoded payload before it was disabled via Group Policy

📄 [Attack Playbook](attacks/01-metasploit-reverse-shell/attack-playbook.pdf) — Kill chain breakdown, commands, detection per phase  
📄 [Log Analysis Writeup](attacks/01-metasploit-reverse-shell/log-analysis.pdf) — Wazuh alert triage, gap analysis, tuning recommendations  
📄 [Incident Report](attacks/01-metasploit-reverse-shell/incident-report.pdf) — Executive summary, IOCs, timeline, remediation steps

---

## Skills Demonstrated

- Wazuh SIEM configuration and alert analysis
- Sysmon event monitoring and log correlation
- Metasploit exploitation chain (payload generation, delivery, execution, C2)
- MITRE ATT&CK framework mapping
- Kill chain analysis and detection gap identification
- Custom Wazuh rule writing
- Documentation 
