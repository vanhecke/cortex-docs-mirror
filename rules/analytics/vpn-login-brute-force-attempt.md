# VPN login Brute-Force attempt

ID: analytics/vpn-login-brute-force-attempt
Severity: Informational
Type: analytics
MITRE: Brute Force (T1110), Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A user account failed to log in to a VPN service multiple times in a short time period. This may indicate a brute-force attack.

## Goal

An attacker attempts to gain access to the account.

## Response

Verify successful connections by the user account, as these can indicate the attacker managed to guess the credentials. Analyze login patterns for abnormal times, locations, or IPs for suspicious activity. Look for VPN login attempts from countries where the organization does not typically operate. Cross-reference the IP addresses with threat intelligence sources. Follow further actions taken by the account.

## Variation 1: Successful VPN Login Brute Force

Name: Successful VPN Login Brute Force
Severity: Low

## Variation 2: VPN login brute-force attempt with suspicious characteristics

Name: VPN login brute-force attempt with suspicious characteristics
Severity: Low
