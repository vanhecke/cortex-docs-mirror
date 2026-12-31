# AWS S3 bucket or object was exposed to public access
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Public Exposure, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-s3-bucket-or-object-was-exposed-to-public-access

## Description

AWS S3 bucket or object was publicly shared.

## Attacker's goals

The attacker wants to maintain indirect control over the resource. The attacker intends to allow public access, making it harder to detect future activity. Attackers are constantly monitoring for public assets to steal sensitive information.

## Investigative actions

Check if the identity intended to change the state of the bucket or object to public. Review the bucket and object ACL policies. Verify whether exposed objects contain any sensitive information. Restrict permissions for the identity if needed.

## Variations (fields that differ from the rule above)

### AWS S3 bucket was exposed to public access by admin cloud identity
Sev: Informational

### AWS S3 bucket was exposed to public access containing sensitive information
Sev: High
