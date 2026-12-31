# A cloud identity invoked IAM related persistence operations
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098); Create Account: Cloud Account (T1136.003); Valid Accounts: Cloud Accounts (T1078.004); Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-cloud-identity-invoked-iam-related-persistence-operations

## Description

A cloud identity invoked IAM related persistence operations.

## Attacker's goals

Maintain persistence in cloud environments.

## Investigative actions

Check what API calls were executed by the identity. Check what cloud resources were affected. Look for signs that the identity is compromised.

## Variations (fields that differ from the rule above)

### A cloud identity invoked IAM related persistence operations with anomalous indicators
Sev: Medium

### A cloud identity invoked compute instance related persistence operations
Tech: Event Triggered Execution (T1546); Implant Internal Image (T1525); Account Manipulation: Additional Cloud Credentials (T1098.001)

**Description:**
A cloud identity invoked compute instance related persistence operations.

### A cloud identity invoked compute function related persistence operations
Tech: Event Triggered Execution (T1546)

**Description:**
A cloud identity invoked compute function related persistence operations.
