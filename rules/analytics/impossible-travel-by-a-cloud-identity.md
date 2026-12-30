# Impossible travel by a cloud identity

ID: analytics/impossible-travel-by-a-cloud-identity
Severity: Informational
Type: analytics
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: OCI Analytics

Cloud identity activity detected from distant geographic regions within an short time window. This suggests unauthorized use of credentials, possibly indicating a compromised account.

## Goal

Obtain and abuse credentials of cloud accounts.

## Response

Verify if the identity's credentials have been compromised. Examine the recent activity of the identity in question.

## Variation 1: Impossible travel by an unusual cloud identity

Name: Impossible travel by an unusual cloud identity
Severity: Low
