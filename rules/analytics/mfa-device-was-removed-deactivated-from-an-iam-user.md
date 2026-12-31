# MFA device was removed/deactivated from an IAM user
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mfa-device-was-removed-deactivated-from-an-iam-user

## Description

Deactivate an MFA device and disassociate it from an IAM user.

## Attacker's goals

This may allow an attacker to gain access to the IAM user.

## Investigative actions

Check if IAM requires MFA to be enabled.

## Variations (fields that differ from the rule above)

### MFA device was removed/deactivated from an IAM user with anomalous indicators
Sev: Medium
