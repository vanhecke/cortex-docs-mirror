# Recurring rare domain access to dynamic DNS domain

ID: analytics/recurring-rare-domain-access-to-dynamic-dns-domain
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls

The endpoint is periodically connecting to an external domain that it and its peers rarely use. Access to this domain has occurred repeatedly over multiple days. This connection pattern is consistent with malware connecting to its command and control server for updates and operating instructions.

## Goal

Communicate with malware running on your network to control malware activities, perform software updates on the malware, or to take inventory of infected machines.

## Response

Identify the process/user contacting the remote domain and determine whether the traffic is malicious. Look for other endpoints on your network that are also periodically contacting the suspicious domain.
