# Remote usage of an Azure Service Principal token

ID: analytics/remote-usage-of-an-azure-service-principal-token
Severity: Low
Type: analytics_bioc
MITRE: Steal Application Access Token (T1528), Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

An Azure Service Principal token was used externally of the cloud environment.

## Goal

Exfiltrate valid token and abuse it remotely.

## Response

Verify whether the service principal should be used remotely. Check what API calls were executed by the service principal. Determine whether the service principal is compromised.

## Variation 1: Remote usage of an Azure Service Principal token from an unusual ASN

Name: Remote usage of an Azure Service Principal token from an unusual ASN
Severity: High

## Variation 2: Remote usage of an Azure Service Principal token from an unusual IP

Name: Remote usage of an Azure Service Principal token from an unusual IP
Severity: Medium
