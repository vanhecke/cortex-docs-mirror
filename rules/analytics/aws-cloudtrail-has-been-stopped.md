# AWS CloudTrail has been stopped
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-cloudtrail-has-been-stopped

## Description

A cloud trail logging has been stopped, which indicates that AWS API calls are not recorded in that trail.

## Attacker's goals

Evade detection by limiting collected data.

## Investigative actions

Verify whether the identity attempted to stop trail logging. Determine if additional trails continue to log activity.

## Variations (fields that differ from the rule above)

### AWS CloudTrail has been stopped
Sev: Medium

### AWS CloudTrail has been stopped
Sev: Low
