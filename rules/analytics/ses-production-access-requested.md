# SES Production Access Requested

ID: analytics/ses-production-access-requested
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts: Email Accounts (T1586.002)
Tactics: Resource Development (TA0042)
Data sources: AWS Audit Log
Modules: Cloud

An identity requested to move the SES account from a restricted sandbox mode into production mode.

## Goal

Use the existing account to send phishing or spread malware at scale.

## Response

Check if the identity has performed any email-related operations in the past. Check if this account should be used for email sending.

## Variation 1: SES Production Access Requested by an unusual identity

Name: SES Production Access Requested by an unusual identity
Severity: Low
Description: An identity requested to move the SES account from a restricted sandbox mode into production mode. The identity was not seen performing any operations in SES in the last 30 days.
