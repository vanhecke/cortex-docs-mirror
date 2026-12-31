# Azure application URI modification
Sev: Informational
Tactic: Persistence (TA0003); Lateral Movement (TA0008)
Tech: Account Manipulation (T1098); Use Alternate Authentication Material (T1550)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-application-uri-modification

## Description

An identity added or updated an Azure application's URI.

## Attacker's goals

An attacker may add certificates or modify authentication methods of an application to authenticate as the application.

## Investigative actions

Check whether the account that modified the URI is supposed to perform such actions. Check for possible logins from the application modified. Check for possible account consents or credential changes regarding the application. Follow further actions done by the application.

## Variations (fields that differ from the rule above)

### Suspicious Azure application URI modification
Sev: Low
