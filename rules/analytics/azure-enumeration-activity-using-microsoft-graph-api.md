# Azure enumeration activity using Microsoft Graph API

ID: analytics/azure-enumeration-activity-using-microsoft-graph-api
Severity: Informational
Type: analytics
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs

The Microsoft Graph API was used to enumerate an Azure tenant.

## Goal

Map the Azure tenant and detect potential resources to abuse.

## Response

Check the identity's role designation in the organization. Identify which available resources were discovered. Investigate if the discovered resources were used to extract sensitive information or perform other attacks in the cloud environment.

## Variation 1: Azure sensitive resources enumeration activity using Microsoft Graph API

Name: Azure sensitive resources enumeration activity using Microsoft Graph API
Description: Microsoft Graph API was used to enumerate sensitive resources in Azure tenant.
