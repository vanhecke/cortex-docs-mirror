# Azure account creation by a non-standard account

ID: analytics/azure-account-creation-by-a-non-standard-account
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Create Account (T1136)
Tactics: Persistence (TA0003)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An Azure AD account creation was performed by a user that doesn't typically create users.

## Goal

Create a backdoor account for later access to Azure AD or Azure resources, or delete evidence of such an account.

## Response

Follow further actions by the initiator. Check for new resource creations by the new user. Check if the new user was added to a privileged role. Follow further actions done by the new user.

## Variation 1: Unusual Azure account creation by a non-standard account

Name: Unusual Azure account creation by a non-standard account
Severity: Low
