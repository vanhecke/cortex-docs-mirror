# AWS support case creation
Sev: Informational
Tactic: Discovery (TA0007); Privilege Escalation (TA0004)
Tech: Cloud Infrastructure Discovery (T1580); Account Manipulation (T1098)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-support-case-creation

## Description

A cloud identity has created a new case in AWS support.

## Attacker's goals

Obtaining a list of resources that could be targeted for lateral movement or convincing AWS's support to perform actions on their behalf.

## Investigative actions

Investigate any unusual activity originating from the suspected identity. View the contents of the newly created case {case_id} .
