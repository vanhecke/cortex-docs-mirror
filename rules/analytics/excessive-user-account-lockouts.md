# Excessive user account lockouts
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Brute Force (T1110); Brute Force: Password Spraying (T1110.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/excessive-user-account-lockouts

## Description

A high amount of user accounts were locked out from a single source host in a short time period. This may be the result of a brute-force or password spray attack.

## Attacker's goals

An attacker may be attempting to gain unauthorized access to user accounts.

## Investigative actions

Investigate the associated authentication attempts and login failures (e.g. 4740, 4625, 4776 events). Determine if any programs have stored outdated credentials, causing account lockouts. Find the computer responsible for the lockouts and verify if it exists on the domain. Monitor services that may be running with a user's credentials.

## Variations (fields that differ from the rule above)

### Excessive user account lockouts from a suspicious source
Sev: Medium

### Excessive account lockouts on suspicious users
Sev: Medium
