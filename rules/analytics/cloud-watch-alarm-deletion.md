# Cloud Watch alarm deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/cloud-watch-alarm-deletion

## Description

A Cloud Watch alarm was deleted.

## Attacker's goals

Delete alarm to evade detection.

## Investigative actions

Check the identity that deleted the alarm. Check the which resource were related to the deleted alarm.
