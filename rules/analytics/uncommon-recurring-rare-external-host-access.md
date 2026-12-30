# Uncommon recurring rare external host access

ID: analytics/uncommon-recurring-rare-external-host-access
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041), Remote Access Tools (T1219)
Tactics: Command and Control (TA0011), Exfiltration (TA0010)
Data sources: XDR Agent
Tags: Abnormal Communication Analytics

A process has established recurring connections to an uncommon external host.

## Goal

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines. Additionally, establish command and control channels for remote malware control, conduct discovery activities to gather information about the target environment, or exfiltrate sensitive data from compromised systems.

## Response

Identify the process contacting the remote host and determine whether the traffic is malicious. Look for other endpoints on your network that are also periodically contacting the same external host. Inspect the domain or URL for malicious indicators or its presence in threat intelligence feeds and reputation lists.

## Variation 1: Uncommon recurring rare external host access by an automated penetration testing tool

Name: Uncommon recurring rare external host access by an automated penetration testing tool
Severity: High

## Variation 2: Uncommon recurring rare external host access to a dynamic DNS domain

Name: Uncommon recurring rare external host access to a dynamic DNS domain
Severity: Low

## Variation 3: Uncommon recurring rare external host access initiated by a cron job

Name: Uncommon recurring rare external host access initiated by a cron job
Severity: Low
MITRE: Application Layer Protocol (T1071), Scheduled Task/Job: Cron (T1053.003), Scheduled Transfer (T1029)
Tactics: Command and Control (TA0011), Execution (TA0002), Persistence (TA0003), Exfiltration (TA0010)

## Variation 4: Uncommon recurring rare external host access with a rare top-level domain

Name: Uncommon recurring rare external host access with a rare top-level domain
Severity: Low

## Variation 5: Uncommon recurring rare external host access using an exfiltration tool

Name: Uncommon recurring rare external host access using an exfiltration tool
Severity: Low

## Variation 6: Uncommon recurring rare external host access with a sensitive file in actor or causality command line

Name: Uncommon recurring rare external host access with a sensitive file in actor or causality command line
Severity: Low
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041), Steal Application Access Token (T1528), System Owner/User Discovery (T1033), OS Credential Dumping (T1003)
Tactics: Exfiltration (TA0010), Credential Access (TA0006), Discovery (TA0007), Command and Control (TA0011)
