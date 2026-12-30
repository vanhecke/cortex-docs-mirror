# Uncommon Linux process communication to a rare external host

ID: analytics/uncommon-linux-process-communication-to-a-rare-external-host
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: Abnormal Communication Analytics

An uncommon process is connecting to an external domain that is rarely accessed within the organization. This connection pattern is consistent with malware initiating connection to its command and control server.

## Goal

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines.

## Response

Identify the process contacting the remote domain and determine whether the traffic is malicious. Look for other endpoints on your network that are alsocontacting the suspicious domain. Inspect the domain or URL for suspicious indicators or its presence in malicious reputation lists.

## Variation 1: Uncommon Linux process communication to a rare external host by an automated penetration testing tool

Name: Uncommon Linux process communication to a rare external host by an automated penetration testing tool
Severity: Medium

## Variation 2: Uncommon Linux process communication to a rare external host involving a code sharing website

Name: Uncommon Linux process communication to a rare external host involving a code sharing website
Severity: Low
MITRE: Application Layer Protocol (T1071), Web Service (T1102)

## Variation 3: Uncommon Linux process communication to a rare external host involving a low-prevalence process connecting to a rare Top-Level Domain

Name: Uncommon Linux process communication to a rare external host involving a low-prevalence process connecting to a rare Top-Level Domain
Severity: Low

## Variation 4: Uncommon Linux process communication to a rare external host with an external IP in the command line

Name: Uncommon Linux process communication to a rare external host with an external IP in the command line
Severity: Low

## Variation 5: Uncommon Linux process communication to a rare external host using a data transfer tool

Name: Uncommon Linux process communication to a rare external host using a data transfer tool
Severity: Low
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041)
Tactics: Command and Control (TA0011), Exfiltration (TA0010)

## Variation 6: Uncommon Linux process communication to a rare external host identified as global anomaly

Name: Uncommon Linux process communication to a rare external host identified as global anomaly
Severity: Low
