# Unusual cloud identity impersonation
Sev: Low
Tactic: Privilege Escalation (TA0004); Stealth (TA0005); Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access (T1548.005); Trusted Relationship (T1199)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-cloud-identity-impersonation

## Description

A cloud identity attempted to impersonate another identity for the first time.

## Attacker's goals

Escalate privileges and bypass access controls Avoid detection throughout their compromise.

## Investigative actions

Check the identity's designation. Verify that the identity did not perform any sensitive operation on behalf of the impersonated identity.

## Variations (fields that differ from the rule above)

### Unusual cloud identity impersonation of a management role
Sev: Informational

**Description:**
A cloud identity attempted to impersonate a management role for the first time.

### Suspicious cloud identity impersonation was succeeded
Sev: Medium

**Description:**
A cloud identity has impersonated another identity for the first time.

### Suspicious cloud identity impersonation was failed
Sev: Informational

**Description:**
A cloud identity has failed to impersonate another identity.
