# Remote usage of an App engine Service Account token

ID: analytics/remote-usage-of-an-app-engine-service-account-token
Severity: Informational
Type: analytics_bioc
MITRE: Steal Application Access Token (T1528), Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A GCP Service Account token, which is attached to an app engine, was used externally of the cloud environment.

## Goal

Exfiltrate token and abuse it remotely.

## Response

Check if the Service Account was attached to a specific app engine. Check if the Service Account was used by a user. Check if the relevant app engine is compromised.

## Variation 1: Suspicious usage of App engine Service Account token

Name: Suspicious usage of App engine Service Account token
Severity: High
