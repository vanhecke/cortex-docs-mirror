# User accessed multiple O365 AIP sensitive files
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories (T1213); Data from Local System (T1005)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: O365 DLP Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-accessed-multiple-o365-aip-sensitive-files

## Description

A user accessed multiple O365 AIP sensitive files.

## Attacker's goals

An attacker is attempting to collect sensitive information.

## Investigative actions

Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account. Check what sensitivity labels are detected and how suspicious they are. Examine the user's account history for suspicious behavior.
