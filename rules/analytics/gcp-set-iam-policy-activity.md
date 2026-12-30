# GCP set IAM policy activity

ID: analytics/gcp-set-iam-policy-activity
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Gcp Audit Log
Modules: Cloud

A cloud identity had modified a resource policy bindings.

## Goal

Maintain persistent access or escalate privileges within cloud environment.

## Response

Verify which permissions were granted to the identity.
