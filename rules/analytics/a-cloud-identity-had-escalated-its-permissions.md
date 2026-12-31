# A cloud identity had escalated its permissions
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Account Manipulation (T1098)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-cloud-identity-had-escalated-its-permissions

## Description

A cloud identity had updated its permissions.

## Attacker's goals

Escalate privileges.

## Investigative actions

Verify which permissions were granted to the identity.

## Variations (fields that differ from the rule above)

### A cloud identity with high administrative activity had escalated its permissions

**Description:**
A cloud identity with high administrative activity had updated its permissions.

### A cloud compute service had escalated its permissions
Sev: Medium

**Description:**
A cloud compute service had updated its permissions.

### A cloud non-human identity had escalated its permissions
Sev: Low

**Description:**
A cloud non-human identity had updated its permissions.

### A cloud identity escalated its permissions to a high privilege role/policy
Sev: Low

**Description:**
A cloud identity escalated its permissions by adding itself to a high privileged policy/role/group.
