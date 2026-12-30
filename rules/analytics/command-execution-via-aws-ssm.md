# Command execution via AWS SSM

ID: analytics/command-execution-via-aws-ssm
Severity: Medium
Type: analytics
MITRE: Cloud Administration Command (T1651), Remote Services: Direct Cloud VM Connections (T1021.008)
Tactics: Execution (TA0002), Lateral Movement (TA0008)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity performed multiple unusual activities leading to code execution using AWS Systems Manager service.

## Goal

Gaining unauthorized access, executing unauthorized commands or compromising sensitive information within the target system.

## Response

Investigate the activities related to the suspected identity. Examine the code executed on the target instance(s).
