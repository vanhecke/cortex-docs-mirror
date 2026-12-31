# Suspicious External RDP Login
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: External Remote Services (T1133)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-external-rdp-login

## Description

An unusual successful RDP connection by a user from an external IP. This may be indicative of using stolen credentials or malicious activity.

## Attacker's goals

The attacker attempts to gain access to the accounts through RDP from an external source.

## Investigative actions

Identify the user performing RDP and check that it is authorized. Check whether this IP has a malicious reputation. Reset the user's password. Follow further actions done by the user.
