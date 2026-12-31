# VPN login Brute-Force attempt
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Brute Force (T1110); Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/vpn-login-brute-force-attempt

## Description

A user account failed to log in to a VPN service multiple times in a short time period. This may indicate a brute-force attack.

## Attacker's goals

An attacker attempts to gain access to the account.

## Investigative actions

Verify successful connections by the user account, as these can indicate the attacker managed to guess the credentials. Analyze login patterns for abnormal times, locations, or IPs for suspicious activity. Look for VPN login attempts from countries where the organization does not typically operate. Cross-reference the IP addresses with threat intelligence sources. Follow further actions taken by the account.

## Variations (fields that differ from the rule above)

### Successful VPN Login Brute Force
Sev: Low

### VPN login brute-force attempt with suspicious characteristics
Sev: Low
