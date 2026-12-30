# Rare MS-Update traffic over HTTP

ID: analytics/rare-ms-update-traffic-over-http
Severity: Informational
Type: analytics_bioc
MITRE: Exploitation of Remote Services (T1210)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

The endpoint requested an MS-Update operation with abnormal HTTP traffic characteristics.

## Goal

The Windows Server Update Services enable machines to discover and download software updates from a dedicated update server. Attacker may use the MS-Update protocol to execute unauthorized code through Microsoft binaries.

## Response

Inspect the legitimacy of the server as a WSUS functioning server. Verify that your MS-Update network routine is HTTPS enforced* Verify that this MS-Update server is not a newly deployed server as part of a legitimate IT activity.
