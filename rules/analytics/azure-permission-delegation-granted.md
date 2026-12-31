# Azure permission delegation granted
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-permission-delegation-granted

## Description

An identity delegated permissions to access a certain resource or application.

## Attacker's goals

Gain access to sensitive data.* Gain control over user accounts.

## Investigative actions

Check the user access logs for any suspicious activity.* Review the permissions granted and the scope of the permissions.

## Variations (fields that differ from the rule above)

### Azure permission delegation granted by an Azure AD privileged user
Sev: Low
