# A user logged in to the AWS console for the first time
Sev: Low
Tactic: Initial Access (TA0001); Persistence (TA0003); Lateral Movement (TA0008)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Account Manipulation: Additional Cloud Credentials (T1098.001); Remote Services: Cloud Services (T1021.007)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-user-logged-in-to-the-aws-console-for-the-first-time

## Description

A user logged in to the AWS console for the first time.

## Attacker's goals

Evading detections by performing direct operations using the AWS console. Performing non-automatic operations easily.

## Investigative actions

Check if the identity is an AWS identity. Investigate which operations were performed by the identity.

## Variations (fields that differ from the rule above)

### A non-user identity logged in to the AWS console for the first time
Sev: Medium

**Description:**
A non-user identity logged in to the AWS console for the first time.

### A user logged in to the AWS console for the first time with anomalous indicators
Sev: Medium
