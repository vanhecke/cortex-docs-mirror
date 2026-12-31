# SES Production Access Requested
Sev: Informational
Tactic: Resource Development (TA0042)
Tech: Compromise Accounts: Email Accounts (T1586.002)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ses-production-access-requested

## Description

An identity requested to move the SES account from a restricted sandbox mode into production mode.

## Attacker's goals

Use the existing account to send phishing or spread malware at scale.

## Investigative actions

Check if the identity has performed any email-related operations in the past. Check if this account should be used for email sending.

## Variations (fields that differ from the rule above)

### SES Production Access Requested by an unusual identity
Sev: Low

**Description:**
An identity requested to move the SES account from a restricted sandbox mode into production mode. The identity was not seen performing any operations in SES in the last 30 days.
