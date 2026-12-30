# Cloud penetration testing tool activity

ID: analytics/cloud-penetration-testing-tool-activity
Severity: High
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs

A cloud API was successfully executed using a known cloud penetration testing tool.

## Goal

Leverage known attack tools to enumerate resources, identify vulnerabilities, or exploit cloud configurations.

## Response

Confirm if authorized penetration testing activity is currently scheduled. Review the API operations performed by the identity to determine the intent and scope of the activity.

## Variation 1: Cloud penetration testing tool usage attempt

Name: Cloud penetration testing tool usage attempt
Severity: Informational
Description: A failed cloud API was executed using a known cloud penetration testing tool.

## Variation 2: Cloud security assessment tool activity

Name: Cloud security assessment tool activity
Severity: Low
Description: A cloud API was successfully executed using a known cloud security assessment tool.

## Variation 3: Cloud penetration testing tool activity by Azure application

Name: Cloud penetration testing tool activity by Azure application
Severity: Informational
Description: A cloud API was successfully executed using a known cloud penetration testing tool by an Azure application.
