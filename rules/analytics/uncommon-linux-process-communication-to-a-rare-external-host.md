# Uncommon Linux process communication to a rare external host
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: XDR Agent
Tags: Abnormal Communication Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-linux-process-communication-to-a-rare-external-host

## Description

An uncommon process is connecting to an external domain that is rarely accessed within the organization. This connection pattern is consistent with malware initiating connection to its command and control server.

## Attacker's goals

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines.

## Investigative actions

Identify the process contacting the remote domain and determine whether the traffic is malicious. Look for other endpoints on your network that are alsocontacting the suspicious domain. Inspect the domain or URL for suspicious indicators or its presence in malicious reputation lists.

## Variations (fields that differ from the rule above)

### Uncommon Linux process communication to a rare external host by an automated penetration testing tool
Sev: Medium

### Uncommon Linux process communication to a rare external host involving a code sharing website
Sev: Low
Tech: Application Layer Protocol (T1071); Web Service (T1102)

### Uncommon Linux process communication to a rare external host involving a low-prevalence process connecting to a rare Top-Level Domain
Sev: Low

### Uncommon Linux process communication to a rare external host with an external IP in the command line
Sev: Low

### Uncommon Linux process communication to a rare external host using a data transfer tool
Sev: Low
Tactic: Command and Control (TA0011); Exfiltration (TA0010)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041)

### Uncommon Linux process communication to a rare external host identified as global anomaly
Sev: Low
