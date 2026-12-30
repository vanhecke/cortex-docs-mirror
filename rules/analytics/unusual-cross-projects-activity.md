# Unusual cross projects activity

ID: analytics/unusual-cross-projects-activity
Severity: Low
Type: analytics_bioc
MITRE: Trusted Relationship (T1199)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud

A suspicious activity between different cloud projects.

## Goal

Abuse an existing connection and pivot through multiple projects to find their target.

## Response

Check if the identity intended to perform actions on the project. Check the operations that were performed on the project {caller_project}. Check if the identity performed additional operations in the cloud environment that might be malicious.

## Variation 1: Suspicious cross projects activity

Name: Suspicious cross projects activity
Severity: Medium
