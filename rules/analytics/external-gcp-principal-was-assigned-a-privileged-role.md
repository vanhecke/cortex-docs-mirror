# External GCP principal was assigned a privileged role

ID: analytics/external-gcp-principal-was-assigned-a-privileged-role
Severity: Medium
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Gcp Audit Log
Modules: Cloud

An external principal was assigned a privileged role on a GCP project.

## Goal

Maintain persistent access or escalate privileges within cloud environment.

## Response

Verify which permissions were granted to the external principal.
