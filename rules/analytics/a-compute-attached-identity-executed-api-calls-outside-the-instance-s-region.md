# A compute-attached identity executed API calls outside the instance's region
Sev: Informational
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Steal Application Access Token (T1528); Unsecured Credentials (T1552)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-compute-attached-identity-executed-api-calls-outside-the-instance-s-region

## Description

A compute-attached identity performed actions outside the compute instance region.

## Attacker's goals

Exfiltrate token and abuse it remotely.

## Investigative actions

Verify whether the compute-attached identity's credentials were intentionally used remotely. Check what API calls were executed using instance's attached role. Check if the suspected instance is compromised.

## Variations (fields that differ from the rule above)

### A compute-attached identity executed API calls outside the Lambda function's region

**Description:**
A compute-attached identity performed actions outside the Lambda function region.

### A compute-attached identity executed API calls outside the instance's region from an unusual geolocation and ASN
Sev: High

### A compute-attached identity executed API calls outside the instance's region from an unusual geolocation
Sev: Medium

### A compute-attached identity executed API calls outside the instance's region from an unusual ASN
Sev: Low

### A compute-attached identity executed API calls outside the instance's region
Sev: Low

### A compute-attached identity failed to execute API calls outside the instance's region
