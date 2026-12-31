# GCP Service Account key creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/gcp-service-account-key-creation

## Description

A GCP service account key was created. An attacker might use this technique to evade detection.

## Attacker's goals

Persistence using the created key.

## Investigative actions

Check what actions were taken using the newly created service account key. Check what other actions were taken by the identity that created the key.
