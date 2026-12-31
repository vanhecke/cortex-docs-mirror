# Multiple failed AWS assume role attempts
Sev: Informational
Tactic: Discovery (TA0007); Privilege Escalation (TA0004)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access (T1548.005); Account Discovery: Cloud Account (T1087.004)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/multiple-failed-aws-assume-role-attempts

## Description

An AWS identity performed an unusual high number of failed assume role attempts.

## Attacker's goals

Identify accessible roles and move laterally or escalate privileges within a cloud environment.

## Investigative actions

Check if the attempting identity is aware of this activity and if its recent behavior appears suspicious. Evaluate if the source IP address or user agent associated with these attempts is known or suspicious. Verify if any successful assume role operations occurred from the same identity around the same time. Review any additional activity from the specific roles the identity assumed.

## Variations (fields that differ from the rule above)

### Suspicious multiple failed AWS assume role attempts
Sev: Medium
