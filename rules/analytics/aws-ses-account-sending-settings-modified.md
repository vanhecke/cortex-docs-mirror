# AWS SES account sending settings modified
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-ses-account-sending-settings-modified

## Description

AWS SES account sending settings were modified.

## Attacker's goals

Gain access to confidential emails of an organization. Compromise the organization's cloud Email infrastructure.

## Investigative actions

Check whether the SES Email sending setting modification was intentional.
