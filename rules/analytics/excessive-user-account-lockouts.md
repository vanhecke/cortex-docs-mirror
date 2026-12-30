# Excessive user account lockouts

ID: analytics/excessive-user-account-lockouts
Severity: Low
Type: analytics
MITRE: Brute Force (T1110), Brute Force: Password Spraying (T1110.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A high amount of user accounts were locked out from a single source host in a short time period. This may be the result of a brute-force or password spray attack.

## Goal

An attacker may be attempting to gain unauthorized access to user accounts.

## Response

Investigate the associated authentication attempts and login failures (e.g. 4740, 4625, 4776 events). Determine if any programs have stored outdated credentials, causing account lockouts. Find the computer responsible for the lockouts and verify if it exists on the domain. Monitor services that may be running with a user's credentials.

## Variation 1: Excessive user account lockouts from a suspicious source

Name: Excessive user account lockouts from a suspicious source
Severity: Medium

## Variation 2: Excessive account lockouts on suspicious users

Name: Excessive account lockouts on suspicious users
Severity: Medium
