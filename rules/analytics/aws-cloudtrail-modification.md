# AWS CloudTrail modification
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-cloudtrail-modification

## Description

An identity updated a CloudTrail trail configuration.

## Attacker's goals

Evade detection by limiting collected data.

## Investigative actions

Review the activity of the identity that modified the trail's configuration. Check which trail is affected by this change. Verify whether a new destination has been set for log archiving.

## Variations (fields that differ from the rule above)

### AWS CloudTrail modification
Sev: Medium
Tactic: Defense Impairment (TA0112); Discovery (TA0007)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002); Cloud Service Discovery (T1526)

### AWS CloudTrail modification
Sev: Low
