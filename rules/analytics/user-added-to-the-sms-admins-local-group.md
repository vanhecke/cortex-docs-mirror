# User added to the SMS Admins local group

ID: analytics/user-added-to-the-sms-admins-local-group
Severity: Low
Type: analytics
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Microsoft SCCM Analytics

A user was added to the SMS Admins local group. This may indicate a potential attack targeting the Microsoft Configuration Manager infrastructure.

## Goal

Gain administrative control over Microsoft Configuration Manager to facilitate lateral movement, deploy malicious payloads, or exfiltrate data.

## Response

Verify the activity with the performing user. Confirm that the group addition was not accidental. Review related logs (e.g., Active Directory, SCCM logs) to identify the source of the modification and associated accounts. Investigate the user's activity before and after the addition to determine if any unauthorized actions or privilege escalation attempts occurred.

## Variation 1: User added to the SMS Admins group and removed

Name: User added to the SMS Admins group and removed
Severity: Medium
Description: A user was added to the SMS Admins group and removed within a short period of time, which may be a sign of compromise.
