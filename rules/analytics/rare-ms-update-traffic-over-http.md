# Rare MS-Update traffic over HTTP
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Exploitation of Remote Services (T1210)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-ms-update-traffic-over-http

## Description

The endpoint requested an MS-Update operation with abnormal HTTP traffic characteristics.

## Attacker's goals

The Windows Server Update Services enable machines to discover and download software updates from a dedicated update server. Attacker may use the MS-Update protocol to execute unauthorized code through Microsoft binaries.

## Investigative actions

Inspect the legitimacy of the server as a WSUS functioning server. Verify that your MS-Update network routine is HTTPS enforced* Verify that this MS-Update server is not a newly deployed server as part of a legitimate IT activity.
