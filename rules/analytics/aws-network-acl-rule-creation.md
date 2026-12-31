# AWS network ACL rule creation
Sev: Informational
Tactic: Persistence (TA0003); Exfiltration (TA0010)
Tech: External Remote Services (T1133); Exfiltration Over Alternative Protocol (T1048)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-network-acl-rule-creation

## Description

An AWS network ACL rule was created with a specific rule number.

## Attacker's goals

Deleting an ingress rule may allow an attacker to gain persistence in the cloud environment. Deleting an egress rule may enable data exfiltration.

## Investigative actions

Check the VPC affected by this change. Verify the rule number (as rules are applied in order). Determine whether the rule is ingress or egress.
