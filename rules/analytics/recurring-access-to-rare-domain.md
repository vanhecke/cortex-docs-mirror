# Recurring access to rare domain
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: Palo Alto Networks Firewall EAL Logs; Palo Alto Networks Firewall threat Logs; XDR Agent; Third-Party Firewalls
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/recurring-access-to-rare-domain

## Description

The endpoint is periodically connecting to an external domain (categorized as malware) that it and its peers rarely use. Access to this domain has occurred repeatedly over multiple days. This connection pattern is consistent with malware connecting to its command and control server for updates and operating instructions.

## Attacker's goals

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines.

## Investigative actions

Identify the process/user contacting the remote domain and determine whether the traffic is malicious. Look for other endpoints on your network that are also periodically contacting the suspicious domain.

## Variations (fields that differ from the rule above)

### Recurring access to rare domain

**Description:**
The endpoint is periodically connecting to an external domain (categorized as command-and-control) that it and its peers rarely use. Access to this domain has occurred repeatedly over multiple days. This connection pattern is consistent with malware connecting to its command and control server for updates and operating instructions.
