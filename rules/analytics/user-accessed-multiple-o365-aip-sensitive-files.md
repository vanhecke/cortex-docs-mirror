# User accessed multiple O365 AIP sensitive files

ID: analytics/user-accessed-multiple-o365-aip-sensitive-files
Severity: Informational
Type: analytics
MITRE: Data from Information Repositories (T1213), Data from Local System (T1005)
Tactics: Collection (TA0009)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: O365 DLP Analytics

A user accessed multiple O365 AIP sensitive files.

## Goal

An attacker is attempting to collect sensitive information.

## Response

Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account. Check what sensitivity labels are detected and how suspicious they are. Examine the user's account history for suspicious behavior.
