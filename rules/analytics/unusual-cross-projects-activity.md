# Unusual cross projects activity
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Trusted Relationship (T1199)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-cross-projects-activity

## Description

A suspicious activity between different cloud projects.

## Attacker's goals

Abuse an existing connection and pivot through multiple projects to find their target.

## Investigative actions

Check if the identity intended to perform actions on the project. Check the operations that were performed on the project {caller_project}. Check if the identity performed additional operations in the cloud environment that might be malicious.

## Variations (fields that differ from the rule above)

### Suspicious cross projects activity
Sev: Medium
