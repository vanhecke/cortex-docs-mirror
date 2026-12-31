# Owner added to Azure application
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Steal Application Access Token (T1528)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/owner-added-to-azure-application

## Description

An identity was added as an owner to an Azure application.

## Attacker's goals

An attacker may add owners to an application to authenticate as the application later on and access resources.

## Investigative actions

Check if the added account is new to the organization. Check whether the account that added the new owner is supposed to perform such actions. Check for possible logins from the application modified. Follow further actions done by the application.
