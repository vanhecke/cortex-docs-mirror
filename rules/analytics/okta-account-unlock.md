# Okta account unlock
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/okta-account-unlock

## Description

Okta user account was unlocked.

## Attacker's goals

The attacker's goal is to gain unauthorized access to sensitive information or resources and to gain control over the locked account.

## Investigative actions

Monitor the user account for indications of compromise, such as irregular login patterns or atypical activities. Examine the user's actions preceding and following the activation of the alert. Initiate contact with the user to verify the authenticity of the account unlock action. Check account the user successfully authenticated after the event. Continue monitoring the account for any subsequent actions that may indicate suspicious behavior.

## Variations (fields that differ from the rule above)

### Okta account unlock with suspicious characteristics
Sev: Low
