# Cloud impersonation attempt by unusual identity type

ID: analytics/cloud-impersonation-attempt-by-unusual-identity-type
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Trusted Relationship (T1199)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A suspicious identity type has attempted to impersonate another identity.

## Goal

Escalate privileges to bypass access controls Avoid detection throughout their compromise.

## Response

Check the identity's designation. Verify that the identity did not perform sensitive operation on behalf of the impersonated identity.

## Variation 1: Cloud impersonation attempt of a management role by unusual identity type

Name: Cloud impersonation attempt of a management role by unusual identity type
Description: An unusual cloud identity type attempted to impersonate a management role.

## Variation 2: Successful cloud impersonation by an unusual identity type

Name: Successful cloud impersonation by an unusual identity type
Severity: Medium
Description: A suspicious identity type has successfully impersonated another identity.
