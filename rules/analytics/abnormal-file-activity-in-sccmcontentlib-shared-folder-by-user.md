# Abnormal File Activity in SCCMContentLib Shared Folder by user
Sev: Informational
Tactic: Credential Access (TA0006); Privilege Escalation (TA0004)
Tech: Valid Accounts: Domain Accounts (T1078.002); Unsecured Credentials (T1552)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Microsoft SCCM Analytics
ActP: 14 Days
TestP: 30 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-file-activity-in-sccmcontentlib-shared-folder-by-user

## Description

A user generated suspicious file activity within the SCCMContentLib shared folder, which is considered a high-value target for attackers.

## Attacker's goals

Attackers aim to exploit misconfigurations in Microsoft Configuration Manager to access sensitive data, such as credentials and certificates, stored within the SCCMContentLib. This access can facilitate lateral movement and further compromise within the network.

## Investigative actions

Verify the activity with the performing user. Check if SCCM admin credentials were accessed or exfiltrated. Review SCCM logs to identify unauthorized queries or modifications. Investigate recent access to the extracted files and their contents. Check other security logs (e.g., Windows Event Logs, SIEM alerts) for suspicious behavior. Identify the originating system and assess if it has been compromised. Monitor for any further lateral movement or privilege escalation attempts.

## Variations (fields that differ from the rule above)

### Suspicious File Activity in SCCMContentLib Shared Folder by user
Sev: Low
