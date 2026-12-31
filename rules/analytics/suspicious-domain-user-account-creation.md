# Suspicious domain user account creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Create Account: Domain Account (T1136.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-domain-user-account-creation

## Description

A user was observed creating a rare domain account.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Check the user who created the account and verify its activity.
