# Azure Temporary Access Pass (TAP) registered to an account
Sev: Informational
Tactic: Stealth (TA0005); Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-temporary-access-pass-tap-registered-to-an-account

## Description

An identity registered an Azure Temporary Access Pass (TAP) to an account.

## Attacker's goals

A TAP can allow setting of other authentication methods and can be used as an initial replacement of a multifactor authentication.

## Investigative actions

Check if the account that got the TAP should get it. Check whether the account that registered the TAP is supposed to perform such actions. Check if the TAP was registered to a privileged account. Follow further actions done by the initiator and the account with the TAP.

## Variations (fields that differ from the rule above)

### Azure Temporary Access Pass (TAP) registered to a privileged account
Sev: Medium

### Abnormal Azure Temporary Access Pass (TAP) account registration
Sev: Low
