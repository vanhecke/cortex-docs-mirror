# Azure enumeration activity using Microsoft Graph API
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Service Discovery (T1526)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-enumeration-activity-using-microsoft-graph-api

## Description

The Microsoft Graph API was used to enumerate an Azure tenant.

## Attacker's goals

Map the Azure tenant and detect potential resources to abuse.

## Investigative actions

Check the identity's role designation in the organization. Identify which available resources were discovered. Investigate if the discovered resources were used to extract sensitive information or perform other attacks in the cloud environment.

## Variations (fields that differ from the rule above)

### Azure sensitive resources enumeration activity using Microsoft Graph API

**Description:**
Microsoft Graph API was used to enumerate sensitive resources in Azure tenant.
