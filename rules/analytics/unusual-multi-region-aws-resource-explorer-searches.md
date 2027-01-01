# Unusual multi-region AWS Resource Explorer searches
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580); Account Discovery: Cloud Account (T1087.004)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-multi-region-aws-resource-explorer-searches

## Description

An identity performed unusual discovery activity in multiple regions using Resource Explorer's Search operation.

## Attacker's goals

Obtain a list of resources that could be targeted for lateral movement.

## Investigative actions

[shared B0243]
