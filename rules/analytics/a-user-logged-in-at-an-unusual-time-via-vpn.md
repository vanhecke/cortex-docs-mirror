# A user logged in at an unusual time via VPN
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Valid Accounts (T1078)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/a-user-logged-in-at-an-unusual-time-via-vpn

## Description

A user connected to a VPN on a day and hour, which is unusual for this user. This may indicate that the account was compromised.

## Attacker's goals

An attacker is attempting to evade detection.

## Investigative actions

Check the amount of traffic and how long it continues. Follow further actions done by the user.
