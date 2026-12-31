# Azure AD PIM elevation request
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-ad-pim-elevation-request

## Description

An Azure AD PIM elevation request was denied/approved.

## Attacker's goals

Getting elevated permissions to perform malicious actions.

## Investigative actions

Check if the elevation is authorized. Follow further actions or suspicious logins from the elevated account.
