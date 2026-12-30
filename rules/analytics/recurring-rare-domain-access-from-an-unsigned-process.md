# Recurring rare domain access from an unsigned process

ID: analytics/recurring-rare-domain-access-from-an-unsigned-process
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent

An unsigned process is periodically connecting to an external domain that it and its peers rarely use. Access to this domain has occurred repeatedly over multiple days. This connection pattern is consistent with malware connecting to its command and control server for updates and operating instructions.

## Goal

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines.

## Response

Identify the process contacting the remote domain and determine whether the traffic is malicious. Look for other endpoints on your network that are also periodically contacting the suspicious domain. Inspect the domain or URL for suspicious indicators or its presence in malicious reputation lists.

## Variation 1: Recurring rare domain access from an uncommon unsigned process

Name: Recurring rare domain access from an uncommon unsigned process
Severity: Medium

## Variation 2: Recurring access to a rare domain associated with known threats

Name: Recurring access to a rare domain associated with known threats
Severity: Medium
