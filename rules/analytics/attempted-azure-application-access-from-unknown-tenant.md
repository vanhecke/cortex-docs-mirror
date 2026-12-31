# Attempted Azure application access from unknown tenant
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Trusted Relationship (T1199)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/attempted-azure-application-access-from-unknown-tenant

## Description

A Microsoft Graph API was unsuccessfully executed by an Azure application from an unknown tenant.

## Attacker's goals

Abuse serverless services to execute code in cloud environments.

## Investigative actions

Validate the legitimacy of the tenant in question. Investigate any unusual activity originating from the application.

## Variations (fields that differ from the rule above)

### Attempted Azure application access from an unusual tenant
Sev: Medium

### Azure application access from unknown tenant
Sev: Low

**Description:**
A Microsoft Graph API was executed by an Azure application from an unknown tenant.
