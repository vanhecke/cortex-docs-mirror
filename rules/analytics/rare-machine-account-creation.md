# Rare machine account creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Create Account (T1136)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-machine-account-creation

## Description

A user was observed creating a machine account for the first time.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Verify the activity of the user who created the account. Follow actions performed by the new machine account.
