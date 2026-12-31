# AWS Storage Gateway file share enumeration
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580); Cloud Service Discovery (T1526)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-storage-gateway-file-share-enumeration

## Description

AWS Storage Gateway file shares were enumerated.

## Attacker's goals

Enumerate the organizational structure to plan lateral movement.

## Investigative actions

Review recent activity related to the identity and the affected cloud environment. Check for other enumeration activity or attempts to access sensitive resources.
