# AWS SSM send command attempt

ID: analytics/aws-ssm-send-command-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services: Direct Cloud VM Connections (T1021.008), Cloud Administration Command (T1651)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Lateral Movement Analytics, SSM Remote Management Analytics

An identity executed an AWS SSM Document.

## Goal

Gaining unauthorized access, executing unauthorized commands, or compromising sensitive information within the target system.

## Response

Examine the code in the SSM document, and the target objects. Validate the permissions and roles associated with the user initiating the SSM session to ensure they align with the expected level of access. Follow further actions taken by the identity or on the relevant targets.

## Variation 1: AWS SSM SendCommand targeting multiple instances

Name: AWS SSM SendCommand targeting multiple instances
Severity: Low

## Variation 2: Unusual AWS SSM send command

Name: Unusual AWS SSM send command
Severity: Low
