# AWS Password Policy Discovery

ID: analytics/aws-password-policy-discovery
Severity: Low
Type: analytics_bioc
MITRE: Password Policy Discovery (T1201)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity has viewed the AWS account password policy.

## Goal

Obtaining the account password policy facilitates password brute-force attacks and enables lateral movement.

## Response

Investigate any unusual activity originating from the suspected identity.
