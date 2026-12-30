# Uncommon sensitive filesystem registry hive access

ID: analytics/uncommon-sensitive-filesystem-registry-hive-access
Severity: Informational
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003), OS Credential Dumping: Security Account Manager (T1003.002)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A sensitive registry hive was accessed from the filesystem by an uncommon actor, which is used for credentials dumping.

## Goal

Adversary may attempt to extract credentials from the Windows Registry Credentials can then be used to perform lateral movement and access restricted information.

## Response

Investigate the process that tried to access the registry hive file. Investigate the actions of the user, for which his credentials were stored in the registry hive file.

## Variation 1: Uncommon filesystem registry SAM hive access by a lolbin actor in a shadow copy folder

Name: Uncommon filesystem registry SAM hive access by a lolbin actor in a shadow copy folder
Severity: High

## Variation 2: Uncommon sensitive filesystem registry hive access by a lolbin actor in a shadow copy folder

Name: Uncommon sensitive filesystem registry hive access by a lolbin actor in a shadow copy folder
Severity: Medium

## Variation 3: Uncommon sensitive filesystem registry hive access by a rare unsigned actor in a shadow copy folder

Name: Uncommon sensitive filesystem registry hive access by a rare unsigned actor in a shadow copy folder
Severity: Medium

## Variation 4: Uncommon sensitive filesystem registry hive access by a rare unsigned actor

Name: Uncommon sensitive filesystem registry hive access by a rare unsigned actor
Severity: Low
