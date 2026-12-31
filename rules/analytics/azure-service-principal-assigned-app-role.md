# Azure service principal assigned app role
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-service-principal-assigned-app-role

## Description

An identity assigned an app role (permissions) to a service principal.

## Attacker's goals

An attacker may add roles to service principals that will allow them to access sensitive information and perform other actions.

## Investigative actions

Check if the added service principle is new to the organization. Check whether the account that added the app role is supposed to perform such actions. Check for possible logins and actions from the service principle with the role. Follow further actions done by the application and the assigner.
