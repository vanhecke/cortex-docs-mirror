# Impossible traveler - VPN

ID: analytics/impossible-traveler-vpn
Severity: Low
Type: analytics
MITRE: Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A user connected to a VPN service from multiple remote countries in a short period of time, which should normally be impossible. This may indicate the account is compromised.

## Goal

Gain user-account credentials.

## Response

Check if the user routed their traffic via a proxy, or shared their credentials with a remote employee.

## Variation 1: Possible Impossible traveler via VPN

Name: Possible Impossible traveler via VPN
Severity: Informational

## Variation 2: VPN impossible traveler from a VPN or proxy

Name: VPN impossible traveler from a VPN or proxy
Severity: Informational

## Variation 3: VPN impossible traveler with an unusual parameter

Name: VPN impossible traveler with an unusual parameter
Severity: Medium
