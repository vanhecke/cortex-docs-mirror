# Unusual Identity and Access Management (IAM) activity
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001); Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-identity-and-access-management-iam-activity

## Description

A cloud identity performed an unusual IAM operation.

## Attacker's goals

Manipulate IAM configuration to strengthen the foothold in the cloud environment of the organization, by creating new accounts, modifying credentials, and permissions. Using the modified accounts, the attacker may perform additional activities in an evasive manner.

## Investigative actions

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive IAM operation that it shouldn't.

## Variations (fields that differ from the rule above)

### Unusual Identity and Access Management (IAM) activity executed from a cloud Internet facing instance
Sev: Medium

**Description:**
A cloud Internet facing instance performed an unusual IAM operation.

### Unusual Identity and Access Management (IAM) activity
Sev: Low

**Description:**
A cloud non-user identity performed an unusual IAM operation.
