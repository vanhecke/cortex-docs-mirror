# Unusual Identity and Access Management (IAM) activity

ID: analytics/unusual-identity-and-access-management-iam-activity
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001), Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

A cloud identity performed an unusual IAM operation.

## Goal

Manipulate IAM configuration to strengthen the foothold in the cloud environment of the organization, by creating new accounts, modifying credentials, and permissions. Using the modified accounts, the attacker may perform additional activities in an evasive manner.

## Response

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive IAM operation that it shouldn't.

## Variation 1: Unusual Identity and Access Management (IAM) activity executed from a cloud Internet facing instance

Name: Unusual Identity and Access Management (IAM) activity executed from a cloud Internet facing instance
Severity: Medium
Description: A cloud Internet facing instance performed an unusual IAM operation.

## Variation 2: Unusual Identity and Access Management (IAM) activity

Severity: Low
Description: A cloud non-user identity performed an unusual IAM operation.
