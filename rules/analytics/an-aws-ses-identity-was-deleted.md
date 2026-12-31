# An AWS SES identity was deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-ses-identity-was-deleted

## Description

An AWS SES identity has been deleted.

## Attacker's goals

Gain access to confidential emails of an organization.

## Investigative actions

Check whether the identity that executed the API should be making this action.
