# Authentication method added to an Azure account

ID: analytics/authentication-method-added-to-an-azure-account
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity attempted to add an Azure authentication method.

## Goal

An attacker can add an authentication method to an account, so they can have later access to the tenant and resources.

## Response

Check if the authentication method is legitimate in the organization. Check whether the identity is permitted to perform such actions. Follow the account for possible suspicious or unusual logins.

## Variation 1: Suspicious authentication method addition to privileged Azure account

Name: Suspicious authentication method addition to privileged Azure account
Severity: Medium
Description: A privileged user added an Azure authentication method.

## Variation 2: Suspicious authentication method addition to Azure account

Name: Suspicious authentication method addition to Azure account
Severity: Low
Description: An identity added an Azure authentication method.
