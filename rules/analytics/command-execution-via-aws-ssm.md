# Command execution via AWS SSM
Sev: Medium
Tactic: Execution (TA0002); Lateral Movement (TA0008)
Tech: Cloud Administration Command (T1651); Remote Services: Direct Cloud VM Connections (T1021.008)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 30 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/command-execution-via-aws-ssm

## Description

A cloud identity performed multiple unusual activities leading to code execution using AWS Systems Manager service.

## Attacker's goals

Gaining unauthorized access, executing unauthorized commands or compromising sensitive information within the target system.

## Investigative actions

Investigate the activities related to the suspected identity. Examine the code executed on the target instance(s).
