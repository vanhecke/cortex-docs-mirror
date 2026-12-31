# Cloud impersonation attempt by unusual identity type
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078); Trusted Relationship (T1199)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-impersonation-attempt-by-unusual-identity-type

## Description

A suspicious identity type has attempted to impersonate another identity.

## Attacker's goals

Escalate privileges to bypass access controls Avoid detection throughout their compromise.

## Investigative actions

Check the identity's designation. Verify that the identity did not perform sensitive operation on behalf of the impersonated identity.

## Variations (fields that differ from the rule above)

### Cloud impersonation attempt of a management role by unusual identity type

**Description:**
An unusual cloud identity type attempted to impersonate a management role.

### Successful cloud impersonation by an unusual identity type
Sev: Medium

**Description:**
A suspicious identity type has successfully impersonated another identity.
