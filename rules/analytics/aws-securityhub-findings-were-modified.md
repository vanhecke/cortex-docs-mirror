# AWS SecurityHub findings were modified
Sev: Informational
Tactic: Defense Impairment (TA0112); Stealth (TA0005)
Tech: Disable or Modify Tools (T1685); Indicator Removal (T1070)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-securityhub-findings-were-modified

## Description

AWS SecurityHub findings were modified.

## Attacker's goals

Bypass security measures implemented by AWS SecurityHub.

## Investigative actions

Check the current AWS SecurityHub settings and verify they are configured properly.
