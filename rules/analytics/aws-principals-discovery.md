# AWS principals discovery
Sev: Low
Tactic: Discovery (TA0007)
Tech: Account Discovery: Cloud Account (T1087.004)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-principals-discovery

## Description

A cloud identity has enumerated principals.

## Attacker's goals

Obtaining a list of principals that could be targeted for lateral movement.

## Investigative actions

[shared B0243]
