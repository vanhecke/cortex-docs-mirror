# An AWS GuardDuty IP set was created
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-guardduty-ip-set-was-created

## Description

An AWS GuardDuty IP set has been created.

## Attacker's goals

Evade detection.

## Investigative actions

Check which IP set has been modified and confirm the changes.
