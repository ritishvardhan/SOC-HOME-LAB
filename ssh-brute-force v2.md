# Investigation: SSH Brute-Force from Kali

> Fill every `[ ... ]` from your own Wazuh data, then delete this line. Do not publish guessed values.

| Field | Value |
|-------|-------|
| Date | [date of the attack] |
| Analyst | [your name] |
| Severity | [Low / Medium / High] |
| Status | [Closed, lab exercise] |

## 1. Summary
Hydra was run from the Kali VM (10.0.2.6) against SSH on [target host and IP]. Wazuh logged repeated authentication failures. [One sentence: did any login succeed?]

## 2. Detection
- Tool that detected it: Wazuh (host authentication logs)
- Rule IDs that fired: [e.g. 5710, 5716, 5712, 5763. Copy from your alerts]
- First alert time: [time]
- Number of failed logins: [count from the histogram]
- Screenshot: `images/[your hydra or ssh screenshot].png`

## 3. Investigation steps
1. Opened the alert and noted source IP 10.0.2.6 and target [host].
2. Searched Wazuh for all events from 10.0.2.6 in the surrounding 15 minutes.
3. Checked Suricata alerts for the same source IP: [was there a prior Nmap scan alert? Y/N]
4. Searched the target for a successful login from 10.0.2.6: [result]
5. Checked FIM and Sysmon on the target for changes after the burst: [result]

## 4. Timeline
| Time | Event | Source |
|------|-------|--------|
| [time] | Nmap scan from 10.0.2.6 | Suricata |
| [time] | First failed SSH login | Wazuh |
| [time] | Brute-force rule fires | Wazuh |
| [time] | [Attack stopped / login succeeded] | Wazuh |

## 5. Conclusion
[True positive. Attack was controlled lab activity. Login succeeded or failed.]

## 6. Response (what I would do in production)
- Block the source IP at the firewall.
- Disable SSH password login and require keys.
- Install fail2ban or an equivalent lockout.
- If a login had succeeded: reset the credential, review the account's activity, and check for persistence.

## 7. Lessons learned
- [Which rule was useful or noisy?]
- [What would you tune?]
