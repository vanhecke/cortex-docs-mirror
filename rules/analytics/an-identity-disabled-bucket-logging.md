# An identity disabled bucket logging
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Data Detection & Response, Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-identity-disabled-bucket-logging

## Description

An identity disabled bucket logging.

## Attacker's goals

Avoid detection by disabling cloud logging capabilities.

## Investigative actions

Determine whether this activity was done on purpose. Examine additional API calls made by the identity.
