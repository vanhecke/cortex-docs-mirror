# Suspicious Azure enumeration activity

ID: analytics/suspicious-azure-enumeration-activity
Severity: Medium
Type: analytics
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs

An Azure identity performed resource enumeration across multiple services using Microsoft Graph.

## Goal

Map the Azure tenant and detect potential resources to abuse.

## Response

Check the identity's role designation in the organization. Identify which resources were discovered. Investigate if the discovered resources were used to extract sensitive information or perform other attacks in the cloud environment.
