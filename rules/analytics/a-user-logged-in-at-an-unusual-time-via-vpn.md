# A user logged in at an unusual time via VPN

ID: analytics/a-user-logged-in-at-an-unusual-time-via-vpn
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Stealth (TA0005)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A user connected to a VPN on a day and hour, which is unusual for this user. This may indicate that the account was compromised.

## Goal

An attacker is attempting to evade detection.

## Response

Check the amount of traffic and how long it continues. Follow further actions done by the user.
