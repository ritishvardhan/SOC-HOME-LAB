
# SOC Home Lab: SIEM + IDS + Endpoint Monitoring

A home-lab Security Operations Center built to answer one question: **if I attack my own network, does every layer of my monitoring see it, and can I see it all in one place?**

The lab combines a SIEM/HIDS (Wazuh), a network IDS (Suricata), and endpoint telemetry (Sysmon + Wazuh agents). Attacks from a Kali VM were run against it and the detections were investigated in the Wazuh dashboard.

![Wazuh agent overview](images/00-wazuh-agent-overview.png)

---

## Architecture

| Role | Machine | Purpose |
|------|---------|---------|
| SIEM / HIDS / FIM / vuln detection | Ubuntu (Wazuh manager, indexer, dashboard) | Central collection, correlation and alerting |
| Network IDS + target | Linux Lite (`linux-lite`) | Runs Suricata (primary NIDS) and Zeek (network metadata); hosts Apache and an SSH service as attack targets |
| Linux endpoint | Linux Mint (`ritish-mint`) | Additional Linux agent reporting to Wazuh |
| Windows endpoints | Windows 10 (`win10`) and a clone (`WIN10-LAB2`) | Wazuh agents with Sysmon for endpoint telemetry |
| Attacker | Kali Linux | Recon, brute-force and web-scanning tools |

All machines run as VMs on a single host-only/NAT lab network (10.0.2.0/24).

**Data flow:** endpoints and the sensor send logs to the Wazuh manager through the Wazuh agent. Suricata writes `eve.json`, which the agent on `linux-lite` forwards. Sysmon events are collected from the Windows event channel. The manager decodes the logs, applies rules, and indexes alerts for the dashboard.

> An architecture diagram is in progress and will be added as `architecture-diagram.png`.

## Log sources

| Source | Type | Where it shows up in Wazuh |
|--------|------|----------------------------|
| Suricata `eve.json` | Network IDS alerts | `data.alert.signature`, rule 86601 |
| `/var/log/auth.log` (sshd) | Host authentication | rule 5760 and related sshd rules |
| Wazuh syscheck (FIM) | File integrity | rules 550, 553, 554 |
| Sysmon (Windows) | Endpoint telemetry | `data.win.system.providerName: Microsoft-Windows-Sysmon`, MITRE-mapped rules |
| Wazuh vulnerability detection | Known CVEs in installed packages | Vulnerability view per agent |

## Attack scenarios and detections

### 1. Reconnaissance: Nmap
`nmap` service and script scans from Kali against the web server. Suricata fired `ET SCAN Possible Nmap User-Agent Observed`, and the alerts appeared in Wazuh.

![Nmap scan from Kali](images/07-nmap-kali.png)
![Nmap detected via Suricata in Wazuh](images/01-nmap-suricata-alerts.png)

### 2. Credential attack: SSH brute-force with Hydra
Hydra ran a small wordlist against SSH on the target. The attack recovered one valid password for a lab test account. Wazuh logged the burst of `sshd: authentication failed` events (rule 5760).

![Hydra from Kali](images/08-hydra-kali.png)
![SSH failures in Wazuh](images/02-ssh-bruteforce-detected.png)

### 3. Web scanning and exploit probes
Nikto and CVE-style probe requests were sent to the Apache server. Suricata raised Emerging Threats signatures for Citrix, F5 and Cisco CVEs plus ColdFusion and HTTP protocol anomalies, all visible in Wazuh.

![Web exploit alerts in Wazuh](images/03-web-exploit-alerts.png)

### 4. File tampering: File Integrity Monitoring
A monitored folder had a file modified, a file created, and a file deleted. Wazuh syscheck raised events for each action in real time.

![FIM events](images/04-fim-events.png)

### 5. Windows endpoint activity: Sysmon
Sysmon was installed with a community configuration on both Windows hosts. Wazuh mapped the events to rules such as discovery activity, PowerShell file deletion and suspicious binary locations.

![Sysmon detections](images/05-sysmon-windows-detections.png)

### 6. Vulnerability detection
Wazuh's vulnerability detection module scanned the agent's package inventory and reported findings by severity.

![Vulnerability detection](images/06-vulnerability-detection.png)

## What worked and what didn't

- **Zeek logs were not forwarded to Wazuh.** Zeek generates `conn`, `dns` and `http` logs locally in JSON. The Wazuh manager rejected them with `Too many fields for JSON decoder`, a known limit with the generic JSON decoder. Suricata is therefore the NIDS feeding Wazuh. Possible fixes are a Zeek script that trims fields, or Filebeat with the Zeek module.
- **Agent connectivity needed care.** Agents showed as disconnected after VM restarts or IP changes, and re-registering them or restarting the service fixed it.
- **Search syntax mattered.** Several early dashboard searches returned nothing because the field names or time ranges were wrong, not because data was missing.

## Skills practised

SIEM deployment and agent management, IDS signature analysis, log decoding and rule matching, MITRE ATT&CK mapping, threat hunting with DQL in the Wazuh dashboard, and troubleshooting a multi-VM telemetry pipeline.

## Roadmap

- [ ] Architecture diagram
- [ ] SOC runbook (health checks, alert triage, escalation criteria, evidence locations)
- [ ] Written investigations for each attack chain
- [ ] Fix Zeek to Wazuh forwarding
- [ ] Two documented purple-team loops

## Disclaimer

Everything here was done in an isolated lab on machines I own. The IP addresses are private lab addresses.

