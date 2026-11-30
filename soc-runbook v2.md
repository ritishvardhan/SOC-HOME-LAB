# SOC Runbook: Home SOC Lab

Operating guide for the lab: Wazuh manager (Ubuntu), Suricata sensor (Linux Lite), Linux Mint endpoint, two Windows 10 endpoints with Sysmon, and a Kali attacker VM.

## Host inventory

| Machine | Role | IP |
|---------|------|----|
| Ubuntu | Wazuh manager (SIEM, HIDS, FIM, vulnerability detection) | 10.0.2.15 |
| Linux Lite | Suricata network IDS, Zeek, Wazuh agent | 10.0.2.4 |
| Linux Mint | Linux endpoint, Wazuh agent | 10.0.2.5 |
| Kali Linux | Attacker VM | 10.0.2.6 |
| win10 | Windows 10 endpoint, Sysmon, Wazuh agent | 10.0.2.7 |
| WIN10-LAB2 | Windows 10 clone, Sysmon, Wazuh agent | 10.0.2.3 |

## 1. Daily health check (5 minutes)

| # | Check | How | Healthy looks like |
|---|-------|-----|--------------------|
| 1 | Manager services | `sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard` | All `active (running)` |
| 2 | Agents connected | Dashboard: Agents, or `sudo /var/ossec/bin/agent_control -l` | All 5 agents `Active` |
| 3 | Alerts arriving | Dashboard: Threat Hunting, last 15 minutes | New events appear, none stale |
| 4 | Suricata running | On Linux Lite: `sudo systemctl status suricata` | `active (running)` |
| 5 | Suricata writing | `sudo tail -n 5 /var/log/suricata/fast.log` | Recent timestamps |
| 6 | Sysmon running | On each Windows host: `Get-Service Sysmon64` in PowerShell | `Running` |
| 7 | Disk space | `df -h` on the manager | Under 80% used |
| 8 | Manager errors | `sudo tail -n 50 /var/ossec/logs/ossec.log` | No repeated ERROR lines |

If an agent shows Disconnected: check the VM is on, the network is reachable, and the agent service is running (`sudo systemctl restart wazuh-agent` on Linux, restart the Wazuh service on Windows).

## 2. Alert triage (per alert)

1. **Read the alert.** Note rule ID, rule level, agent name, source IP, timestamp and description.
2. **Is it expected?** Check whether it came from your own testing (source IP 10.0.2.6 is the Kali attacker VM). If you were not running an attack, treat it as real.
3. **Find related events.** Search the same source IP and agent for 15 minutes before and after. Look for the pattern (scan, then login attempts, then access).
4. **Check across layers.**
   - Network: Suricata alerts for the same source IP.
   - Host: authentication logs, FIM changes.
   - Endpoint: Sysmon process, network and file events.
5. **Classify** the alert:
   - **False positive:** explain why, tune the rule if it repeats.
   - **True positive, contained:** attack failed or was blocked.
   - **True positive, impact:** login succeeded, file changed or process executed.
6. **Record** what you found in `investigations/` using the template.

## 3. Escalation criteria

| Escalate immediately when | Why |
|---------------------------|-----|
| A successful login follows a brute-force burst from the same IP | Likely compromised account |
| FIM shows a change to system or config files you did not make | Possible persistence or tampering |
| Sysmon shows an unexpected process launched by a service, script host or Office app | Possible code execution |
| Alert level 12 or higher | High severity by Wazuh rating |
| The same source hits more than one endpoint | Lateral movement or wide scanning |

In a real SOC, escalate to the Tier 2 analyst or incident lead with the alert IDs, timeline and affected hosts. In this lab, escalation means writing a full incident report.

## 4. Where evidence lives

| Evidence | Location |
|----------|----------|
| All Wazuh alerts (JSON) | Manager: `/var/ossec/logs/alerts/alerts.json` |
| Wazuh archive of all events | Manager: `/var/ossec/logs/archives/` (if enabled) |
| Manager and agent errors | Manager: `/var/ossec/logs/ossec.log` |
| Suricata alert summary | Linux Lite: `/var/log/suricata/fast.log` |
| Suricata full event data | Linux Lite: `/var/log/suricata/eve.json` |
| Zeek network metadata | Linux Lite: Zeek log directory (not forwarded to Wazuh) |
| SSH authentication logs | Linux hosts: `/var/log/auth.log` |
| Windows Sysmon events | Event Viewer: Applications and Services Logs, Microsoft, Windows, Sysmon, Operational |
| File Integrity Monitoring | Dashboard: agent, File Integrity Monitoring |
| Vulnerability detection | Dashboard: agent, Vulnerability Detection |

Paths can differ by install. Adjust any that do not match your setup.

## 5. Known limitations

- Zeek logs are generated locally but are not forwarded to Wazuh (JSON field limit). Check them on the sensor directly.
- Some Wazuh dashboard searches need exact field syntax. If a search returns nothing, check the field name and quoting.

## 6. After an incident

- Write the investigation.
- Note any rule that was noisy or missed an attack.
- Update this runbook with what you learned.
