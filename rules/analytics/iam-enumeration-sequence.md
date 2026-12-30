# IAM Enumeration sequence

ID: analytics/iam-enumeration-sequence
Severity: Informational
Type: analytics
MITRE: Account Discovery (T1087), Permission Groups Discovery (T1069), Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

An identity has executed a sequence of events which may be related to an IAM recon enumeration.

## Goal

Gather information about the cloud environment, including IAM users, groups, roles, and policies.

## Response

Verify whether the API calls were made by the identity and check for any additional related calls.

## Variation 1: Suspicious IAM enumeration sequence

Name: Suspicious IAM enumeration sequence
Severity: Low
Description: A sequence of events which may be related to an IAM recon enumeration was executed by an identity performing suspicious activity.

## Variation 2: IAM Enumeration sequence by a workload identity

Name: IAM Enumeration sequence by a workload identity
Severity: Low

## Variation 3: IAM Enumeration sequence executed from a cloud Internet facing instance

Name: IAM Enumeration sequence executed from a cloud Internet facing instance
Severity: Low
Description: A cloud Internet facing instance performed an unusual IAM enumeration.

## Variation 4: IAM Enumeration sequence by an identity that was not seen before

Name: IAM Enumeration sequence by an identity that was not seen before
Severity: Low

## Variation 5: IAM Enumeration sequence on OCI

Name: IAM Enumeration sequence on OCI
Description: An identity has executed a sequence of events on OCI which may be related to an IAM recon enumeration.

## Variation 6: IAM Enumeration sequence on OCI without principal enumeration

Name: IAM Enumeration sequence on OCI without principal enumeration
Description: An identity has executed a sequence of OCI IAM read operations without enumerating principals or credentials.
