# Multiple failed AWS assume role attempts

ID: analytics/multiple-failed-aws-assume-role-attempts
Severity: Informational
Type: analytics
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access (T1548.005), Account Discovery: Cloud Account (T1087.004)
Tactics: Discovery (TA0007), Privilege Escalation (TA0004)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

An AWS identity performed an unusual high number of failed assume role attempts.

## Goal

Identify accessible roles and move laterally or escalate privileges within a cloud environment.

## Response

Check if the attempting identity is aware of this activity and if its recent behavior appears suspicious. Evaluate if the source IP address or user agent associated with these attempts is known or suspicious. Verify if any successful assume role operations occurred from the same identity around the same time. Review any additional activity from the specific roles the identity assumed.

## Variation 1: Suspicious multiple failed AWS assume role attempts

Name: Suspicious multiple failed AWS assume role attempts
Severity: Medium
