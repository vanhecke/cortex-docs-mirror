# An AWS database service master user password was changed
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Stealth Tactics, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-database-service-master-user-password-was-changed

## Description

An AWS database service master user password was changed.

## Attacker's goals

Gain access and control of the database.

## Investigative actions

Confirm the identity intended to perform this action. Follow further actions done by the identity. Check what other changes were made to the AWS Database instance or cluster.

## Variations (fields that differ from the rule above)

### An AWS Database Service master user password was changed from an unusual country
Sev: Low

### An AWS Database Service master user password was changed by a non-DevOps identity
Sev: Low
