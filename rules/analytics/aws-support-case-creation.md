# AWS support case creation

ID: analytics/aws-support-case-creation
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Infrastructure Discovery (T1580), Account Manipulation (T1098)
Tactics: Discovery (TA0007), Privilege Escalation (TA0004)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity has created a new case in AWS support.

## Goal

Obtaining a list of resources that could be targeted for lateral movement or convincing AWS's support to perform actions on their behalf.

## Response

Investigate any unusual activity originating from the suspected identity. View the contents of the newly created case {case_id} .
