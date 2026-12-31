# Account probing
Sev: Low
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Valid Accounts (T1078); Brute Force (T1110)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/account-probing

## Description

A user failed to log in to multiple hosts it never accessed before in a short amount of time. This may indicate the account is compromised and an attacker is probing for a host it can access with those credentials.

## Attacker's goals

Gain access to hosts by using stolen user-account credentials.

## Investigative actions

Check if the user account was compromised, and which resources it could access.
