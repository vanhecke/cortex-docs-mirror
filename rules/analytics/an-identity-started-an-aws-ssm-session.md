# An identity started an AWS SSM session
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Direct Cloud VM Connections (T1021.008); Remote Services: Cloud Services (T1021.007)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Lateral Movement Analytics, SSM Remote Management Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Days
src: analytics-alerts/alerts-by-name/an-identity-started-an-aws-ssm-session

## Description

An identity started an AWS SSM interactive session.

## Attacker's goals

Gaining unauthorized access, executing unauthorized commands, or compromising sensitive information within the target system.

## Investigative actions

Examine the specifics of the SSM session, including the source IP address, identity, and timestamp. Validate the permissions and roles associated with the user initiating the SSM session to ensure they align with the expected level of access. Follow further actions taken by the identity or on the relevant instance.

## Variations (fields that differ from the rule above)

### An identity started an AWS SSM session with anomalous indicators
Sev: Medium

### An identity started an unusual AWS SSM session
Sev: Medium

### An unusual identity started an AWS SSM session
Sev: Low
