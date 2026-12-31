# Azure conditional access policy creation or modification
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Authentication Process: Conditional Access Policies (T1556.009)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-conditional-access-policy-creation-or-modification

## Description

An Azure conditional access policy was created or modified.

## Attacker's goals

Bypass authentication controls.

## Investigative actions

Investigate the rule's details and confirm its legitimacy. Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
