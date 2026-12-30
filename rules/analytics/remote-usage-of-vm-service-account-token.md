# Remote usage of VM Service Account token

ID: analytics/remote-usage-of-vm-service-account-token
Severity: Informational
Type: analytics_bioc
MITRE: Steal Application Access Token (T1528), Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A GCP Service Account token, which is attached to a VM, was used externally of the cloud environment.

## Goal

Exfiltrate token and abuse it remotely.

## Response

Check if the service account was attached to a specific VM. Check if the service account was used by a user. Check if the relevant VM is compromised.

## Variation 1: Suspicious usage of VM Service Account token

Name: Suspicious usage of VM Service Account token
Severity: High
