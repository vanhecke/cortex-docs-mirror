# AWS SSM send command attempt
Sev: Informational
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Remote Services: Direct Cloud VM Connections (T1021.008); Cloud Administration Command (T1651)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Lateral Movement Analytics, SSM Remote Management Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Days
src: analytics-alerts/alerts-by-name/aws-ssm-send-command-attempt

## Description

An identity executed an AWS SSM Document.

## Attacker's goals

Gaining unauthorized access, executing unauthorized commands, or compromising sensitive information within the target system.

## Investigative actions

Examine the code in the SSM document, and the target objects. Validate the permissions and roles associated with the user initiating the SSM session to ensure they align with the expected level of access. Follow further actions taken by the identity or on the relevant targets.

## Variations (fields that differ from the rule above)

### AWS SSM SendCommand targeting multiple instances
Sev: Low

### Unusual AWS SSM send command
Sev: Low
