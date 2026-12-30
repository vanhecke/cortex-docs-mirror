# GCP sensitive role granted to group

ID: analytics/gcp-sensitive-role-granted-to-group
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Gcp Audit Log
Modules: Cloud

A cloud identity granted a sensitive role to a group.

## Goal

Maintain persistent access or escalate privileges within cloud environment.

## Response

Verify which permissions were granted to the group.

## Variation 1: GCP sensitive role granted to group

Severity: Medium
