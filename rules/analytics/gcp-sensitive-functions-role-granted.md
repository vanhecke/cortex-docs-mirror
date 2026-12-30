# GCP sensitive Functions role granted

ID: analytics/gcp-sensitive-functions-role-granted
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Gcp Audit Log
Modules: Cloud

A cloud identity granted itself a sensitive Functions IAM role.

## Goal

Maintain persistent access or escalate privileges within cloud environment.

## Response

Verify which permissions were granted to the identity.

## Variation 1: GCP sensitive Functions role granted

Severity: Medium
