# An identity started an AWS SSM session

ID: analytics/an-identity-started-an-aws-ssm-session
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services: Direct Cloud VM Connections (T1021.008), Remote Services: Cloud Services (T1021.007)
Tactics: Lateral Movement (TA0008)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Lateral Movement Analytics, SSM Remote Management Analytics

An identity started an AWS SSM interactive session.

## Goal

Gaining unauthorized access, executing unauthorized commands, or compromising sensitive information within the target system.

## Response

Examine the specifics of the SSM session, including the source IP address, identity, and timestamp. Validate the permissions and roles associated with the user initiating the SSM session to ensure they align with the expected level of access. Follow further actions taken by the identity or on the relevant instance.

## Variation 1: An identity started an AWS SSM session with anomalous indicators

Name: An identity started an AWS SSM session with anomalous indicators
Severity: Medium

## Variation 2: An identity started an unusual AWS SSM session

Name: An identity started an unusual AWS SSM session
Severity: Medium

## Variation 3: An unusual identity started an AWS SSM session

Name: An unusual identity started an AWS SSM session
Severity: Low
