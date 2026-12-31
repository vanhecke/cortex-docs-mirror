# Azure account creation by a non-standard account
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098); Create Account (T1136)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-account-creation-by-a-non-standard-account

## Description

An Azure AD account creation was performed by a user that doesn't typically create users.

## Attacker's goals

Create a backdoor account for later access to Azure AD or Azure resources, or delete evidence of such an account.

## Investigative actions

Follow further actions by the initiator. Check for new resource creations by the new user. Check if the new user was added to a privileged role. Follow further actions done by the new user.

## Variations (fields that differ from the rule above)

### Unusual Azure account creation by a non-standard account
Sev: Low
