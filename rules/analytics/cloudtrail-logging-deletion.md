# CloudTrail logging deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloudtrail-logging-deletion

## Description

CloudTrail logging trail deletion.

## Attacker's goals

Evade detection by limiting collected data.

## Investigative actions

Verify whether the identity attempted to delete the trail. Determine whether an additional trail needs to be enabled.

## Variations (fields that differ from the rule above)

### Successful CloudTrail logging deletion by a non-admin identity
Sev: Medium

### Successful CloudTrail logging deletion by an unusual identity
Sev: Low
