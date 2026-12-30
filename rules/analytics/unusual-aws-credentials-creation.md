# Unusual AWS credentials creation

ID: analytics/unusual-aws-credentials-creation
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

AWS utility was used to create an access key and a secret key.

## Goal

Maintain access to an AWS provider.

## Response

Check the machine timeline and look for abnormal activity. Investigate what other calls were made to the AWS account.
