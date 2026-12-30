# Security object deletion in Google Workspace Admin Console

ID: analytics/security-object-deletion-in-google-workspace-admin-console
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

A security object was deleted in Google Workspace Admin Console.

## Goal

Adversaries may modify or disable security rules to avoid detection of their activities.

## Response

Investigate the security object name deleted and whether it was intended. Check if the user was recently granted new elevated permissions that allowed them to delete security rules. Follow other administrative or suspicious actions performed by this user around the same time.

## Variation 1: Security object deletion in Google Workspace Admin Console for the first time

Name: Security object deletion in Google Workspace Admin Console for the first time
Severity: Low
