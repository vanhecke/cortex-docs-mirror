# Suspicious activity on logging bucket
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-activity-on-logging-bucket

## Description

An identity performed a suspicious activity on bucket used to store logs.

## Attacker's goals

Evade detection by tampering the logs.

## Investigative actions

Verify whether the identity attempted to access the bucket. Verify no logs were modified in the bucket.

## Variations (fields that differ from the rule above)

### Suspicious deletion on CloudTrail logging bucket
Sev: Medium

**Description:**
An identity performed a suspicious activity on bucket used to store CloudTrail logs.

### Suspicious deletion on S3 access logs bucket
Sev: Medium

**Description:**
An identity performed a suspicious activity on an S3 bucket used to store access logs.
