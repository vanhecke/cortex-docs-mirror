# VPN Login Password Spray

ID: analytics/vpn-login-password-spray
Severity: Informational
Type: analytics
MITRE: Brute Force: Password Spraying (T1110.003), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

An abnormally high number of users failed to log in to a VPN service from an IP address within a short period of time. This may indicate a password spray attack.

## Goal

An attacker may be attempting to gain unauthorized access to user accounts.

## Response

Analyze the time intervals between login attempts to check for patterns indicative of a password spraying attack. Investigate the cause of the login failures (e.g. incorrect passwords, account lockouts, other factors). Review the geographic regions behind the failed login attempts. Investigate if a successful login was made after unsuccessful attempts. Cross-reference the IP address with threat intelligence sources to see if it is associated with known malicious activity.

## Variation 1: Successful VPN Password Spray Threat Detected with unusual characteristics

Name: Successful VPN Password Spray Threat Detected with unusual characteristics
Severity: Medium

## Variation 2: VPN login password spray with unusual characteristics

Name: VPN login password spray with unusual characteristics
Severity: Low
