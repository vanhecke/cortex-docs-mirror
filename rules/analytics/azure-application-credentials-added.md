# Azure application credentials added
Sev: Informational
Tactic: Persistence (TA0003); Lateral Movement (TA0008)
Tech: Account Manipulation (T1098); Use Alternate Authentication Material (T1550)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-application-credentials-added

## Description

An identity added credentials to an Azure application.

## Attacker's goals

An attacker may add certificates or modify authentication methods of an application to authenticate as the application.

## Investigative actions

Check if the modified application is new to the organization. Check whether the account that modified the credentials is supposed to perform such actions. Check for possible logins from the application modified. Follow further actions done by the application.

## Variations (fields that differ from the rule above)

### Suspicious credential operation on an Azure application
Sev: Medium

**Description:**
An identity added a certificate to an Azure application in a suspicious way.

### Unusual certificate operation on an Azure application
Sev: Low

**Description:**
An identity added a certificate to an Azure application with some unusual parameters.
