# A user observed and reported unusual activity in Okta

ID: analytics/a-user-observed-and-reported-unusual-activity-in-okta
Severity: Informational
Type: analytics
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

A user observed and reported unusual activity in Okta.

## Goal

An attacker tries infiltrating an Okta account to gain unauthorized access to valuable resources.

## Response

Investigate the original event that was reported as suspicious. Contact the user and understand why he reported the activity as suspicious. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account.

## Variation 1: Multiple users have reported the same suspicious activity

Name: Multiple users have reported the same suspicious activity
Severity: Medium
Description: Unusual activity in Okta reported about an IP not linked to an EDR agent, the operation is rare and flagged by multiple users.

## Variation 2: Unusual activity in Okta was reported by a user along with suspicious characteristics

Name: Unusual activity in Okta was reported by a user along with suspicious characteristics
Severity: Low
