# GCP Service Account creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Create Account (T1136)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/gcp-service-account-creation

## Description

A GCP service account was created. An attacker might use this technique to evade detection.

## Attacker's goals

Persistence with service account. An attacker might use this technique to evade detection.

## Investigative actions

Check the identity that created the account and its actions.

## Variations (fields that differ from the rule above)

### GCP Service Account creation with anomalous indicators
Sev: Medium
