# Unusual cloud identity impersonation

ID: analytics/unusual-cloud-identity-impersonation
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access (T1548.005), Trusted Relationship (T1199)
Tactics: Privilege Escalation (TA0004), Stealth (TA0005), Initial Access (TA0001)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A cloud identity attempted to impersonate another identity for the first time.

## Goal

Escalate privileges and bypass access controls Avoid detection throughout their compromise.

## Response

Check the identity's designation. Verify that the identity did not perform any sensitive operation on behalf of the impersonated identity.

## Variation 1: Unusual cloud identity impersonation of a management role

Name: Unusual cloud identity impersonation of a management role
Severity: Informational
Description: A cloud identity attempted to impersonate a management role for the first time.

## Variation 2: Suspicious cloud identity impersonation was succeeded

Name: Suspicious cloud identity impersonation was succeeded
Severity: Medium
Description: A cloud identity has impersonated another identity for the first time.

## Variation 3: Suspicious cloud identity impersonation was failed

Name: Suspicious cloud identity impersonation was failed
Severity: Informational
Description: A cloud identity has failed to impersonate another identity.
