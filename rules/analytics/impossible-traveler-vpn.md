# Impossible traveler - VPN
Sev: Low
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: 3 Hours
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/impossible-traveler-vpn

## Description

A user connected to a VPN service from multiple remote countries in a short period of time, which should normally be impossible. This may indicate the account is compromised.

## Attacker's goals

Gain user-account credentials.

## Investigative actions

Check if the user routed their traffic via a proxy, or shared their credentials with a remote employee.

## Variations (fields that differ from the rule above)

### Possible Impossible traveler via VPN
Sev: Informational

### VPN impossible traveler from a VPN or proxy
Sev: Informational

### VPN impossible traveler with an unusual parameter
Sev: Medium
