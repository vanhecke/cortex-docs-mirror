# Exchange compliance search created

ID: analytics/exchange-compliance-search-created
Severity: Informational
Type: analytics_bioc
MITRE: Email Collection (T1114)
Tactics: Collection (TA0009)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user created an Exchange compliance search. This feature enables Administrators to search mailboxes in an organization.

## Goal

An attacker is searching mailboxes to access sensitive information.

## Response

Follow further actions done by the account. Check to see if the search contained sensitive information. Check if any data was exfiltrated after the search. Look for suspicious search terms.

## Variation 1: Suspicious Exchange compliance search created

Name: Suspicious Exchange compliance search created
Severity: Low
Description: A user created an Exchange compliance search. This feature enables Administrators to search mailboxes in an organization. The query contains potentially suspicious keywords, which could indicate an attempt of sensitive data collection.

## Variation 2: Exchange compliance search created for the first time

Name: Exchange compliance search created for the first time
Severity: Low
