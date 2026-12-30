# User accessed SaaS resource via anonymous link

ID: analytics/user-accessed-saas-resource-via-anonymous-link
Severity: Informational
Type: analytics_bioc
MITRE: Data from Cloud Storage (T1530)
Tactics: Collection (TA0009)
Data sources: Google Workspace Audit Logs, Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection

A user accessed a SaaS resource via an anonymous link.

## Goal

An attacker is attempting to collect sensitive data.

## Response

Check the IP address from which the access originated. Examine the file that was accessed for any sensitive indicators. Follow further actions taken, such as downloading files.

## Variation 1: External user accessed a sensitive SaaS file via anonymous link

Name: External user accessed a sensitive SaaS file via anonymous link
Severity: Low
Description: An external user accessed a sensitive SaaS file via an anonymous link.

## Variation 2: User accessed a public Google Drive document

Name: User accessed a public Google Drive document
Description: A user accessed a Google Drive document that is public on the web.
