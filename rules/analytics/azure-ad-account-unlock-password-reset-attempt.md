# Azure AD account unlock/password reset attempt
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-ad-account-unlock-password-reset-attempt

## Description

An attempt to unlock an Azure AD identity or reset its password has occurred.

## Attacker's goals

An attacker may switch a valid account's password for persistence.

## Investigative actions

Check if the password reset is authorized. Check whether the user who reset the password is permitted to perform such actions. Check if the account is in the password reset group or is acting out of scope. Check whether the user has not completed the password reset and cancelled before successfully passing authentication methods. Follow further actions or suspicious logins from the target account.

## Variations (fields that differ from the rule above)

### Azure AD account unlock/successful password reset
Sev: Low

**Description:**
An identity successfully reset or changed Azure AD password.
