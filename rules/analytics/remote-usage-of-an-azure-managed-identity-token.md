# Remote usage of an Azure Managed Identity token

ID: analytics/remote-usage-of-an-azure-managed-identity-token
Severity: Low
Type: analytics_bioc
MITRE: Steal Application Access Token (T1528), Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Serverless Function Credentials Theft Analytics, Non-Human Identity Analytics

An Azure Managed Identity token, which is attached to a compute service, was used externally of the cloud environment.

## Goal

Exfiltrate valid token and abuse it remotely.

## Response

Verify whether the Managed Identity should be used remotely. Check what API calls were executed by the Managed Identity. Check if the relevant compute service is compromised.

## Variation 1: Remote usage of an Azure Function App's Managed Identity token

Name: Remote usage of an Azure Function App's Managed Identity token
Severity: Medium

## Variation 2: Remote usage of an Azure Automation Account's Managed Identity token

Name: Remote usage of an Azure Automation Account's Managed Identity token
Severity: Medium

## Variation 3: Remote usage of an Azure Managed Identity token from an unusual ASN

Name: Remote usage of an Azure Managed Identity token from an unusual ASN
Severity: High

## Variation 4: Remote usage of an Azure Managed Identity token from an unusual IP

Name: Remote usage of an Azure Managed Identity token from an unusual IP
Severity: Medium
