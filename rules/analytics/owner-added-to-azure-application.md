# Owner added to Azure application

ID: analytics/owner-added-to-azure-application
Severity: Informational
Type: analytics_bioc
MITRE: Steal Application Access Token (T1528)
Tactics: Credential Access (TA0006)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity was added as an owner to an Azure application.

## Goal

An attacker may add owners to an application to authenticate as the application later on and access resources.

## Response

Check if the added account is new to the organization. Check whether the account that added the new owner is supposed to perform such actions. Check for possible logins from the application modified. Follow further actions done by the application.
