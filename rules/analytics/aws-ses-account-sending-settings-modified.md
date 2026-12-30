# AWS SES account sending settings modified

ID: analytics/aws-ses-account-sending-settings-modified
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

AWS SES account sending settings were modified.

## Goal

Gain access to confidential emails of an organization. Compromise the organization's cloud Email infrastructure.

## Response

Check whether the SES Email sending setting modification was intentional.
