# Log enumeration via cloud native logging service
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Log Enumeration (T1654)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/log-enumeration-via-cloud-native-logging-service

## Description

An activity of log enumeration operations via cloud native logging service was detected.

## Attacker's goals

Gaining information about your environment as part of the discovery phase.

## Investigative actions

Check the identity which invoked the operations.

## Variations (fields that differ from the rule above)

### Log enumeration via cloud native logging service invoked by an identity for the first time
Sev: Low
