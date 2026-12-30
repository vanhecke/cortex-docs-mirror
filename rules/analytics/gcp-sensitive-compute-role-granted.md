# GCP sensitive compute role granted

ID: analytics/gcp-sensitive-compute-role-granted
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Gcp Audit Log
Modules: Cloud

A cloud identity granted itself a sensitive compute IAM role.

## Goal

Maintain persistent access or escalate privileges within cloud environment.

## Response

Verify which permissions were granted to the identity.

## Variation 1: GCP sensitive compute role granted

Severity: Medium
