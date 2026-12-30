# Unusual resource modification by newly seen IAM user

ID: analytics/unusual-resource-modification-by-newly-seen-iam-user
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Data Destruction (T1485)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004), Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: OCI Analytics

A cloud resource was modified by a newly seen IAM user.

## Goal

Leverage access to manipulate cloud infrastructure.

## Response

Examine which resources were affected and how. Investigate any unusual activity originating from the identity.

## Variation 1: Unusual Kubernetes resource modification by newly seen IAM user

Name: Unusual Kubernetes resource modification by newly seen IAM user

## Variation 2: Unusual IAM resource modification by newly seen IAM user

Name: Unusual IAM resource modification by newly seen IAM user
Severity: Low
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)

## Variation 3: Unusual resource modification by newly seen IAM user from an uncommon IP

Name: Unusual resource modification by newly seen IAM user from an uncommon IP
Severity: Low
