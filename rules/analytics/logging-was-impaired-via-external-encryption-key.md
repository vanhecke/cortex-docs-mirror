# Logging was impaired via external encryption key
Sev: Medium
Tactic: Impact (TA0040); Defense Impairment (TA0112)
Tech: Data Manipulation (T1565); Disable or Modify Tools (T1685)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/logging-was-impaired-via-external-encryption-key

## Description

The resource was configured with an external key This might be an attempt to disrupt log inspection.

## Attacker's goals

Modifying the key used to encrypt the logs to remain undetected.

## Investigative actions

Check the identity that updated the resource configuration. Check the key used to encrypt the logs.
