# Cloud email sending was enabled

ID: analytics/cloud-email-sending-was-enabled
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts: Email Accounts (T1586.002)
Tactics: Resource Development (TA0042)
Data sources: AWS Audit Log
Modules: Cloud

Cloud email sending was enabled for the cloud account.

## Goal

Use the existing account to send phishing or spread malware.

## Response

Check if the identity has performed any email-related operations in the past. Check if this account should be used for email sending.

## Variation 1: Cloud email sending was enabled by an unusual identity

Name: Cloud email sending was enabled by an unusual identity
Severity: Low
Description: Cloud email sending was enabled for the cloud account. The identity was not seen performing any operations in SES in the last 30 days.
