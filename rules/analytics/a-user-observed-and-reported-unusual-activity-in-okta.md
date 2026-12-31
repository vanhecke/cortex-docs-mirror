# A user observed and reported unusual activity in Okta
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-observed-and-reported-unusual-activity-in-okta

## Description

A user observed and reported unusual activity in Okta.

## Attacker's goals

An attacker tries infiltrating an Okta account to gain unauthorized access to valuable resources.

## Investigative actions

Investigate the original event that was reported as suspicious. Contact the user and understand why he reported the activity as suspicious. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### Multiple users have reported the same suspicious activity
Sev: Medium

**Description:**
Unusual activity in Okta reported about an IP not linked to an EDR agent, the operation is rare and flagged by multiple users.

### Unusual activity in Okta was reported by a user along with suspicious characteristics
Sev: Low
