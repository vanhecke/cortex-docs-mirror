# AWS Config Recorder stopped
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-config-recorder-stopped

## Description

Configuration Recorder was stopped for a resource in AWS Config.

## Attacker's goals

An attacker may change the configuration of the affected resource to remain undetected.

## Investigative actions

Check the identity which stopped the configuration recording. Check what resources are affected by this change.
