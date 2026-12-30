# An Azure identity performed multiple actions that were denied

ID: analytics/an-azure-identity-performed-multiple-actions-that-were-denied
Severity: Informational
Type: analytics
MITRE: Account Discovery (T1087), Permission Groups Discovery (T1069)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs

An identity performed multiple Microsoft Graph actions that were denied, which may indicate it is being misused.

## Goal

Execute various of commands to explore the cloud environment.

## Response

Check the identity's role designation in the organization. Check if there are additional calls executed by the identity.

## Variation 1: An Azure application attempted multiple actions on resources that were denied

Name: An Azure application attempted multiple actions on resources that were denied
Severity: Medium

## Variation 2: An Azure identity attempted multiple actions on resources that were denied

Name: An Azure identity attempted multiple actions on resources that were denied
Severity: Low

## Variation 3: An Azure application performed multiple actions that were denied

Name: An Azure application performed multiple actions that were denied
Severity: Low
