# An Azure identity performed multiple actions that were denied
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087); Permission Groups Discovery (T1069)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-identity-performed-multiple-actions-that-were-denied

## Description

An identity performed multiple Microsoft Graph actions that were denied, which may indicate it is being misused.

## Attacker's goals

Execute various of commands to explore the cloud environment.

## Investigative actions

Check the identity's role designation in the organization. Check if there are additional calls executed by the identity.

## Variations (fields that differ from the rule above)

### An Azure application attempted multiple actions on resources that were denied
Sev: Medium

### An Azure identity attempted multiple actions on resources that were denied
Sev: Low

### An Azure application performed multiple actions that were denied
Sev: Low
