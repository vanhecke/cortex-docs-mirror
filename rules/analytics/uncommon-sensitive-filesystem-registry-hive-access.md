# Uncommon sensitive filesystem registry hive access
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003); OS Credential Dumping: Security Account Manager (T1003.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-sensitive-filesystem-registry-hive-access

## Description

A sensitive registry hive was accessed from the filesystem by an uncommon actor, which is used for credentials dumping.

## Attacker's goals

Adversary may attempt to extract credentials from the Windows Registry Credentials can then be used to perform lateral movement and access restricted information.

## Investigative actions

Investigate the process that tried to access the registry hive file. Investigate the actions of the user, for which his credentials were stored in the registry hive file.

## Variations (fields that differ from the rule above)

### Uncommon filesystem registry SAM hive access by a lolbin actor in a shadow copy folder
Sev: High

### Uncommon sensitive filesystem registry hive access by a lolbin actor in a shadow copy folder
Sev: Medium

### Uncommon sensitive filesystem registry hive access by a rare unsigned actor in a shadow copy folder
Sev: Medium

### Uncommon sensitive filesystem registry hive access by a rare unsigned actor
Sev: Low
