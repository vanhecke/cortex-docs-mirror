# First Azure AD PowerShell operation for a user
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-azure-ad-powershell-operation-for-a-user

## Description

A user performed an Azure AD operation using a PowerShell user-agent for the first time.

## Attacker's goals

Achieve initial access to a company's resources.

## Investigative actions

Follow the actions the user performed using PowerShell. Confirm with the user that the action was intended.
