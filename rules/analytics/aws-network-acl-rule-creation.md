# AWS network ACL rule creation

ID: analytics/aws-network-acl-rule-creation
Severity: Informational
Type: analytics_bioc
MITRE: External Remote Services (T1133), Exfiltration Over Alternative Protocol (T1048)
Tactics: Persistence (TA0003), Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud

An AWS network ACL rule was created with a specific rule number.

## Goal

Deleting an ingress rule may allow an attacker to gain persistence in the cloud environment. Deleting an egress rule may enable data exfiltration.

## Response

Check the VPC affected by this change. Verify the rule number (as rules are applied in order). Determine whether the rule is ingress or egress.
