# AWS STS temporary credentials were generated
Sev: Informational
Tactic: Persistence (TA0003); Initial Access (TA0001); Credential Access (TA0006)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Trusted Relationship (T1199); Forge Web Credentials (T1606)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-sts-temporary-credentials-were-generated

## Description

AWS STS temporary credentials were generated for an AWS identity.

## Attacker's goals

Gain access and persistence to AWS account.

## Investigative actions

Check which operation executed with the new credentials.
