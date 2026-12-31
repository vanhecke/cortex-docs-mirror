# Okta account unlock by admin
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/okta-account-unlock-by-admin

## Description

An administrative user unlocked an Okta account.

## Attacker's goals

The attacker's goal is to gain unauthorized access to sensitive information or resources and to gain control over the locked account.

## Investigative actions

Monitor the user account for indications of compromise, such as irregular login patterns or atypical activities. Investigate abnormal logins, reported suspicious activities, new processes run, and recent configuration changes for any indicators of potential compromise. Examine the user's actions preceding and following the activation of the alert. Initiate contact with the user to verify the authenticity of the account unlock action. Check account the user successfully authenticated after the event. Continue monitoring the account for any subsequent actions that may indicate suspicious behavior.

## Variations (fields that differ from the rule above)

### Suspicious Okta account unlock by admin
Sev: Low
