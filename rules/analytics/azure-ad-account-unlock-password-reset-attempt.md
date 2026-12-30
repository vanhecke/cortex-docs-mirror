# Azure AD account unlock/password reset attempt

ID: analytics/azure-ad-account-unlock-password-reset-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An attempt to unlock an Azure AD identity or reset its password has occurred.

## Goal

An attacker may switch a valid account's password for persistence.

## Response

Check if the password reset is authorized. Check whether the user who reset the password is permitted to perform such actions. Check if the account is in the password reset group or is acting out of scope. Check whether the user has not completed the password reset and cancelled before successfully passing authentication methods. Follow further actions or suspicious logins from the target account.

## Variation 1: Azure AD account unlock/successful password reset

Name: Azure AD account unlock/successful password reset
Severity: Low
Description: An identity successfully reset or changed Azure AD password.
