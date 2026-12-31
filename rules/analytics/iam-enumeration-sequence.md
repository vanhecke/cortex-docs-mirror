# IAM Enumeration sequence
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087); Permission Groups Discovery (T1069); Cloud Service Discovery (T1526)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/iam-enumeration-sequence

## Description

An identity has executed a sequence of events which may be related to an IAM recon enumeration.

## Attacker's goals

Gather information about the cloud environment, including IAM users, groups, roles, and policies.

## Investigative actions

Verify whether the API calls were made by the identity and check for any additional related calls.

## Variations (fields that differ from the rule above)

### Suspicious IAM enumeration sequence
Sev: Low

**Description:**
A sequence of events which may be related to an IAM recon enumeration was executed by an identity performing suspicious activity.

### IAM Enumeration sequence by a workload identity
Sev: Low

### IAM Enumeration sequence executed from a cloud Internet facing instance
Sev: Low

**Description:**
A cloud Internet facing instance performed an unusual IAM enumeration.

### IAM Enumeration sequence by an identity that was not seen before
Sev: Low

### IAM Enumeration sequence on OCI

**Description:**
An identity has executed a sequence of events on OCI which may be related to an IAM recon enumeration.

### IAM Enumeration sequence on OCI without principal enumeration

**Description:**
An identity has executed a sequence of OCI IAM read operations without enumerating principals or credentials.
