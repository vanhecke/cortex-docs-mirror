# Azure Temporary Access Pass (TAP) registered to an account

ID: analytics/azure-temporary-access-pass-tap-registered-to-an-account
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Stealth (TA0005), Privilege Escalation (TA0004)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity registered an Azure Temporary Access Pass (TAP) to an account.

## Goal

A TAP can allow setting of other authentication methods and can be used as an initial replacement of a multifactor authentication.

## Response

Check if the account that got the TAP should get it. Check whether the account that registered the TAP is supposed to perform such actions. Check if the TAP was registered to a privileged account. Follow further actions done by the initiator and the account with the TAP.

## Variation 1: Azure Temporary Access Pass (TAP) registered to a privileged account

Name: Azure Temporary Access Pass (TAP) registered to a privileged account
Severity: Medium

## Variation 2: Abnormal Azure Temporary Access Pass (TAP) account registration

Name: Abnormal Azure Temporary Access Pass (TAP) account registration
Severity: Low
