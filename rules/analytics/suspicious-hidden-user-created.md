# Suspicious hidden user created
Sev: Medium
Tactic: Persistence (TA0003); Stealth (TA0005)
Tech: Create Account (T1136); Hide Artifacts: Hidden Users (T1564.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-hidden-user-created

## Description

A user account was created with a name that mimics a machine account.

## Attacker's goals

Evasion using a valid account.

## Investigative actions

Check the user account created and verify its activity.
