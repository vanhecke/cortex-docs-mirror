# Remote usage of an Azure Managed Identity token
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Steal Application Access Token (T1528); Unsecured Credentials (T1552)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Serverless Function Credentials Theft Analytics, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/remote-usage-of-an-azure-managed-identity-token

## Description

An Azure Managed Identity token, which is attached to a compute service, was used externally of the cloud environment.

## Attacker's goals

Exfiltrate valid token and abuse it remotely.

## Investigative actions

Verify whether the Managed Identity should be used remotely. Check what API calls were executed by the Managed Identity. Check if the relevant compute service is compromised.

## Variations (fields that differ from the rule above)

### Remote usage of an Azure Function App's Managed Identity token
Sev: Medium

### Remote usage of an Azure Automation Account's Managed Identity token
Sev: Medium

### Remote usage of an Azure Managed Identity token from an unusual ASN
Sev: High

### Remote usage of an Azure Managed Identity token from an unusual IP
Sev: Medium
