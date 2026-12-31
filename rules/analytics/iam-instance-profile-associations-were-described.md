# IAM instance profile associations were described
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/iam-instance-profile-associations-were-described

## Description

AWS IAM instance profile associations were described.

## Attacker's goals

Discover infrastructure and resources that are available within a cloud environment.

## Investigative actions

Determine which instance profile associations were described.* Investigate any suspicious activities related to the identity.
