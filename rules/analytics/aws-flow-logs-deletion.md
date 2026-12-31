# AWS Flow Logs deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-flow-logs-deletion

## Description

A cloud identity has deleted one or more Flow Logs records.

## Attacker's goals

Exfiltrate information.

## Investigative actions

Check if the Identity intended to delete the Flow Logs record/s. Check what VPC is affected by this.
