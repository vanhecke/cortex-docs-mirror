# Uncommon recurring rare external host access
Sev: Informational
Tactic: Command and Control (TA0011); Exfiltration (TA0010)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041); Remote Access Tools (T1219)
ReqData: XDR Agent
Tags: Abnormal Communication Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 14 Days
src: analytics-alerts/alerts-by-name/uncommon-recurring-rare-external-host-access

## Description

A process has established recurring connections to an uncommon external host.

## Attacker's goals

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines. Additionally, establish command and control channels for remote malware control, conduct discovery activities to gather information about the target environment, or exfiltrate sensitive data from compromised systems.

## Investigative actions

Identify the process contacting the remote host and determine whether the traffic is malicious. Look for other endpoints on your network that are also periodically contacting the same external host. Inspect the domain or URL for malicious indicators or its presence in threat intelligence feeds and reputation lists.

## Variations (fields that differ from the rule above)

### Uncommon recurring rare external host access by an automated penetration testing tool
Sev: High

### Uncommon recurring rare external host access to a dynamic DNS domain
Sev: Low

### Uncommon recurring rare external host access initiated by a cron job
Sev: Low
Tactic: Command and Control (TA0011); Execution (TA0002); Persistence (TA0003); Exfiltration (TA0010)
Tech: Application Layer Protocol (T1071); Scheduled Task/Job: Cron (T1053.003); Scheduled Transfer (T1029)

### Uncommon recurring rare external host access with a rare top-level domain
Sev: Low

### Uncommon recurring rare external host access using an exfiltration tool
Sev: Low

### Uncommon recurring rare external host access with a sensitive file in actor or causality command line
Sev: Low
Tactic: Exfiltration (TA0010); Credential Access (TA0006); Discovery (TA0007); Command and Control (TA0011)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041); Steal Application Access Token (T1528); System Owner/User Discovery (T1033); OS Credential Dumping (T1003)
