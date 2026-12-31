# DLP sensitive data exposed to external users
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories: Sharepoint (T1213.002); Data from Information Repositories (T1213)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: O365 DLP Analytics, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/dlp-sensitive-data-exposed-to-external-users

## Description

A user triggered an O365 DLP rule match on data that is viewable by external users. This may indicate an attacker's attempt to access sensitive information.

## Attacker's goals

An attacker is attempting to access sensitive information.

## Investigative actions

Review the details of the triggered DLP rule match. Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account. Communicate with the user to verify the legitimacy of the triggered event.

## Variations (fields that differ from the rule above)

### High-severity DLP sensitive data exposed to external users
Sev: Low
