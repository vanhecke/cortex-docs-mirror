# Unusual AWS CLI/SDK activity
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Cloud API (T1059.009)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-aws-cli-sdk-activity

## Description

A cloud identity invoked an API using AWS CLI/SDK for the first time.

## Attacker's goals

Abuse cloud APIs to execute malicious commands.

## Investigative actions

[shared B0243]
