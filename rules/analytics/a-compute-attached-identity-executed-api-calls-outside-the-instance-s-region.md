# A compute-attached identity executed API calls outside the instance's region

ID: analytics/a-compute-attached-identity-executed-api-calls-outside-the-instance-s-region
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Steal Application Access Token (T1528), Unsecured Credentials (T1552)
Tactics: Initial Access (TA0001), Credential Access (TA0006)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A compute-attached identity performed actions outside the compute instance region.

## Goal

Exfiltrate token and abuse it remotely.

## Response

Verify whether the compute-attached identity's credentials were intentionally used remotely. Check what API calls were executed using instance's attached role. Check if the suspected instance is compromised.

## Variation 1: A compute-attached identity executed API calls outside the Lambda function's region

Name: A compute-attached identity executed API calls outside the Lambda function's region
Description: A compute-attached identity performed actions outside the Lambda function region.

## Variation 2: A compute-attached identity executed API calls outside the instance's region from an unusual geolocation and ASN

Name: A compute-attached identity executed API calls outside the instance's region from an unusual geolocation and ASN
Severity: High

## Variation 3: A compute-attached identity executed API calls outside the instance's region from an unusual geolocation

Name: A compute-attached identity executed API calls outside the instance's region from an unusual geolocation
Severity: Medium

## Variation 4: A compute-attached identity executed API calls outside the instance's region from an unusual ASN

Name: A compute-attached identity executed API calls outside the instance's region from an unusual ASN
Severity: Low

## Variation 5: A compute-attached identity executed API calls outside the instance's region

Severity: Low

## Variation 6: A compute-attached identity failed to execute API calls outside the instance's region

Name: A compute-attached identity failed to execute API calls outside the instance's region
