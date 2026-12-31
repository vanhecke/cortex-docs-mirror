# Unusual AWS credentials creation
Sev: Low
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-aws-credentials-creation

## Description

AWS utility was used to create an access key and a secret key.

## Attacker's goals

Maintain access to an AWS provider.

## Investigative actions

Check the machine timeline and look for abnormal activity. Investigate what other calls were made to the AWS account.
