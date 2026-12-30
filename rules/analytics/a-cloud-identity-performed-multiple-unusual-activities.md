# A cloud identity performed multiple unusual activities

ID: analytics/a-cloud-identity-performed-multiple-unusual-activities
Severity: Medium
Type: analytics
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

A cloud identity performed multiple unusual activities across various cloud services.

## Goal

Adversaries may manipulate accounts to pivot to their next point in the environment, and eventually to access or manipulate data.

## Response

Check if the identity intended to preform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).

## Variation 1: A cloud identity performed multiple suspicious activities

Name: A cloud identity performed multiple suspicious activities
Severity: Low
