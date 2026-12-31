# Serial console access was enabled in AWS account
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Direct Cloud VM Connections (T1021.008); Remote Services: Cloud Services (T1021.007)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/serial-console-access-was-enabled-in-aws-account

## Description

Serial console access to EC2 instances was enabled in an AWS account.

## Attacker's goals

Utilize direct access to virtual infrastructure to pivot through a cloud environment.

## Investigative actions

Verify whether serial console access should be enabled.* Investigate which actions were performed via serial console access.
