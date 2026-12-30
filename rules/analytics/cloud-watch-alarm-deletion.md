# Cloud Watch alarm deletion

ID: analytics/cloud-watch-alarm-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

A Cloud Watch alarm was deleted.

## Goal

Delete alarm to evade detection.

## Response

Check the identity that deleted the alarm. Check the which resource were related to the deleted alarm.
