# Recurring rare domain access from an unsigned process
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 14 Days
src: analytics-alerts/alerts-by-name/recurring-rare-domain-access-from-an-unsigned-process

## Description

An unsigned process is periodically connecting to an external domain that it and its peers rarely use. Access to this domain has occurred repeatedly over multiple days. This connection pattern is consistent with malware connecting to its command and control server for updates and operating instructions.

## Attacker's goals

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines.

## Investigative actions

Identify the process contacting the remote domain and determine whether the traffic is malicious. Look for other endpoints on your network that are also periodically contacting the suspicious domain. Inspect the domain or URL for suspicious indicators or its presence in malicious reputation lists.

## Variations (fields that differ from the rule above)

### Recurring rare domain access from an uncommon unsigned process
Sev: Medium

### Recurring access to a rare domain associated with known threats
Sev: Medium
