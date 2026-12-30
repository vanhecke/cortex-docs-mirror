# A cloud identity had escalated its permissions

ID: analytics/a-cloud-identity-had-escalated-its-permissions
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Account Manipulation (T1098)
Tactics: Privilege Escalation (TA0004)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A cloud identity had updated its permissions.

## Goal

Escalate privileges.

## Response

Verify which permissions were granted to the identity.

## Variation 1: A cloud identity with high administrative activity had escalated its permissions

Name: A cloud identity with high administrative activity had escalated its permissions
Description: A cloud identity with high administrative activity had updated its permissions.

## Variation 2: A cloud compute service had escalated its permissions

Name: A cloud compute service had escalated its permissions
Severity: Medium
Description: A cloud compute service had updated its permissions.

## Variation 3: A cloud non-human identity had escalated its permissions

Name: A cloud non-human identity had escalated its permissions
Severity: Low
Description: A cloud non-human identity had updated its permissions.

## Variation 4: A cloud identity escalated its permissions to a high privilege role/policy

Name: A cloud identity escalated its permissions to a high privilege role/policy
Severity: Low
Description: A cloud identity escalated its permissions by adding itself to a high privileged policy/role/group.
