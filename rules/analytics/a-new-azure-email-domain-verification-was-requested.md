# A new Azure email domain verification was requested

ID: analytics/a-new-azure-email-domain-verification-was-requested
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts: Email Accounts (T1586.002)
Tactics: Resource Development (TA0042)
Data sources: Azure Audit Log
Modules: Cloud

A new Azure email domain verification was requested.

## Goal

Use an existing domain to launch phishing attacks from your environment.

## Response

Check if you recognize the added email domain.

## Variation 1: A new Azure email domain verification was requested by an unusual identity

Name: A new Azure email domain verification was requested by an unusual identity
Severity: Low
Description: A new Azure email domain verification was requested. The identity was not seen performing operations on this resource type in the last 30 days.
