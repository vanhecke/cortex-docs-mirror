# An AWS SES identity was deleted

ID: analytics/an-aws-ses-identity-was-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud

An AWS SES identity has been deleted.

## Goal

Gain access to confidential emails of an organization.

## Response

Check whether the identity that executed the API should be making this action.
