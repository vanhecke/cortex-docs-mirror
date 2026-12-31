# Cloud penetration testing tool activity
Sev: High
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/cloud-penetration-testing-tool-activity

## Description

A cloud API was successfully executed using a known cloud penetration testing tool.

## Attacker's goals

Leverage known attack tools to enumerate resources, identify vulnerabilities, or exploit cloud configurations.

## Investigative actions

Confirm if authorized penetration testing activity is currently scheduled. Review the API operations performed by the identity to determine the intent and scope of the activity.

## Variations (fields that differ from the rule above)

### Cloud penetration testing tool usage attempt
Sev: Informational

**Description:**
A failed cloud API was executed using a known cloud penetration testing tool.

### Cloud security assessment tool activity
Sev: Low

**Description:**
A cloud API was successfully executed using a known cloud security assessment tool.

### Cloud penetration testing tool activity by Azure application
Sev: Informational

**Description:**
A cloud API was successfully executed using a known cloud penetration testing tool by an Azure application.
