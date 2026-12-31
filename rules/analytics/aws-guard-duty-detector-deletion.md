# AWS Guard-Duty detector deletion
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-guard-duty-detector-deletion

## Description

AWS Guard-Duty detector was deleted.

## Attacker's goals

This action may assist an attacker to evade detection.

## Investigative actions

Check why the identity deleted the detector. Check what resources are relevant to the deleted detector.
