# MFA device was removed/deactivated from an IAM user

ID: analytics/mfa-device-was-removed-deactivated-from-an-iam-user
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

Deactivate an MFA device and disassociate it from an IAM user.

## Goal

This may allow an attacker to gain access to the IAM user.

## Response

Check if IAM requires MFA to be enabled.

## Variation 1: MFA device was removed/deactivated from an IAM user with anomalous indicators

Name: MFA device was removed/deactivated from an IAM user with anomalous indicators
Severity: Medium
