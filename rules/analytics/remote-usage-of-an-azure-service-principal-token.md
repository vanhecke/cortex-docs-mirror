# Remote usage of an Azure Service Principal token
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Steal Application Access Token (T1528); Unsecured Credentials (T1552)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/remote-usage-of-an-azure-service-principal-token

## Description

An Azure Service Principal token was used externally of the cloud environment.

## Attacker's goals

Exfiltrate valid token and abuse it remotely.

## Investigative actions

Verify whether the service principal should be used remotely. Check what API calls were executed by the service principal. Determine whether the service principal is compromised.

## Variations (fields that differ from the rule above)

### Remote usage of an Azure Service Principal token from an unusual ASN
Sev: High

### Remote usage of an Azure Service Principal token from an unusual IP
Sev: Medium
