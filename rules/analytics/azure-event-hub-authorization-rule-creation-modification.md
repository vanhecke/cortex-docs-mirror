# Azure Event Hub Authorization rule creation/modification
Sev: Informational
Tactic: Persistence (TA0003)
Tech: External Remote Services (T1133)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-event-hub-authorization-rule-creation-modification

## Description

An authorization rule is bound with specific rights, once created within a namespace, which has management permissions.

## Attacker's goals

Persistence using the created/updated rule.

## Investigative actions

Check the identity that created/updated the authorization rule. What actions were taken using the rule.
