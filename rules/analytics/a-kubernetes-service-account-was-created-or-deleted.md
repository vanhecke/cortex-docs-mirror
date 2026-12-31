# A Kubernetes service account was created or deleted
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-service-account-was-created-or-deleted

## Description

A Kubernetes service account was created or deleted.

## Attacker's goals

Maintain persistence using a valid service account.

## Investigative actions

Check which changes were made to the Kubernetes service account.

## Variations (fields that differ from the rule above)

### A Kubernetes service account was created or deleted in a default namespace
