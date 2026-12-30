# A GCP service account was delegated domain-wide authority in Google Workspace

ID: analytics/a-gcp-service-account-was-delegated-domain-wide-authority-in-google-workspace
Severity: Low
Type: analytics_bioc
MITRE: Domain or Tenant Policy Modification (T1484)
Tactics: Privilege Escalation (TA0004)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

A Google Workspace admin has enabled domain-wide delegation to a GCP service account.

## Goal

Malicious Apps can be used to access the organization's Google data.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the new settings look suspicious. Follow further actions done by the account.

## Variation 1: A Google Workspace admin has enabled domain-wide delegation to a GCP service account and granted him access to a sensitive scope

Name: A Google Workspace admin has enabled domain-wide delegation to a GCP service account and granted him access to a sensitive scope
Severity: Medium
