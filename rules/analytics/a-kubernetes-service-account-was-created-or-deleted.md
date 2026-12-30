# A Kubernetes service account was created or deleted

ID: analytics/a-kubernetes-service-account-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API, Non-Human Identity Analytics

A Kubernetes service account was created or deleted.

## Goal

Maintain persistence using a valid service account.

## Response

Check which changes were made to the Kubernetes service account.

## Variation 1: A Kubernetes service account was created or deleted in a default namespace

Name: A Kubernetes service account was created or deleted in a default namespace
