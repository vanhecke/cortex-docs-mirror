# Serial console access was enabled in AWS account

ID: analytics/serial-console-access-was-enabled-in-aws-account
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services: Direct Cloud VM Connections (T1021.008), Remote Services: Cloud Services (T1021.007)
Tactics: Lateral Movement (TA0008)
Data sources: AWS Audit Log
Modules: Cloud

Serial console access to EC2 instances was enabled in an AWS account.

## Goal

Utilize direct access to virtual infrastructure to pivot through a cloud environment.

## Response

Verify whether serial console access should be enabled.* Investigate which actions were performed via serial console access.
