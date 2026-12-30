# GCP sensitive Deployment Manager role granted

ID: analytics/gcp-sensitive-deployment-manager-role-granted
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Gcp Audit Log
Modules: Cloud

A cloud identity granted itself a sensitive Deployment Manager IAM role.

## Goal

Maintain persistent access or escalate privileges within the cloud environment.

## Response

Verify which permissions were granted to the identity.

## Variation 1: GCP sensitive Deployment Manager role granted

Severity: Medium
