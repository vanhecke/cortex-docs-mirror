# AWS root account activity
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-root-account-activity

## Description

The AWS root account has successfully performed an operation in the project.

## Attacker's goals

Use legitimate credentials of a cloud account to access resources.

## Investigative actions

Look for any signs the Root user is compromised. Determine if the Root credentials need to be changed.
