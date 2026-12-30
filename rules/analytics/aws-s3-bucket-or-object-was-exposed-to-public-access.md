# AWS S3 bucket or object was exposed to public access

ID: analytics/aws-s3-bucket-or-object-was-exposed-to-public-access
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Public Exposure, Data Detection & Response

AWS S3 bucket or object was publicly shared.

## Goal

The attacker wants to maintain indirect control over the resource. The attacker intends to allow public access, making it harder to detect future activity. Attackers are constantly monitoring for public assets to steal sensitive information.

## Response

Check if the identity intended to change the state of the bucket or object to public. Review the bucket and object ACL policies. Verify whether exposed objects contain any sensitive information. Restrict permissions for the identity if needed.

## Variation 1: AWS S3 bucket was exposed to public access by admin cloud identity

Name: AWS S3 bucket was exposed to public access by admin cloud identity
Severity: Informational

## Variation 2: AWS S3 bucket was exposed to public access containing sensitive information

Name: AWS S3 bucket was exposed to public access containing sensitive information
Severity: High
