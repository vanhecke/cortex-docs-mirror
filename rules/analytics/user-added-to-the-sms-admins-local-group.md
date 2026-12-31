# User added to the SMS Admins local group
Sev: Low
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Microsoft SCCM Analytics
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-added-to-the-sms-admins-local-group

## Description

A user was added to the SMS Admins local group. This may indicate a potential attack targeting the Microsoft Configuration Manager infrastructure.

## Attacker's goals

Gain administrative control over Microsoft Configuration Manager to facilitate lateral movement, deploy malicious payloads, or exfiltrate data.

## Investigative actions

Verify the activity with the performing user. Confirm that the group addition was not accidental. Review related logs (e.g., Active Directory, SCCM logs) to identify the source of the modification and associated accounts. Investigate the user's activity before and after the addition to determine if any unauthorized actions or privilege escalation attempts occurred.

## Variations (fields that differ from the rule above)

### User added to the SMS Admins group and removed
Sev: Medium

**Description:**
A user was added to the SMS Admins group and removed within a short period of time, which may be a sign of compromise.
