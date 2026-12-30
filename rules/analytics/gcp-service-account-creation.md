# GCP Service Account creation

ID: analytics/gcp-service-account-creation
Severity: Informational
Type: analytics_bioc
MITRE: Create Account (T1136)
Tactics: Persistence (TA0003)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A GCP service account was created. An attacker might use this technique to evade detection.

## Goal

Persistence with service account. An attacker might use this technique to evade detection.

## Response

Check the identity that created the account and its actions.

## Variation 1: GCP Service Account creation with anomalous indicators

Name: GCP Service Account creation with anomalous indicators
Severity: Medium
