# VPN Login Password Spray
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Brute Force: Password Spraying (T1110.003); Brute Force: Password Guessing (T1110.001)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/vpn-login-password-spray

## Description

An abnormally high number of users failed to log in to a VPN service from an IP address within a short period of time. This may indicate a password spray attack.

## Attacker's goals

An attacker may be attempting to gain unauthorized access to user accounts.

## Investigative actions

Analyze the time intervals between login attempts to check for patterns indicative of a password spraying attack. Investigate the cause of the login failures (e.g. incorrect passwords, account lockouts, other factors). Review the geographic regions behind the failed login attempts. Investigate if a successful login was made after unsuccessful attempts. Cross-reference the IP address with threat intelligence sources to see if it is associated with known malicious activity.

## Variations (fields that differ from the rule above)

### Successful VPN Password Spray Threat Detected with unusual characteristics
Sev: Medium

### VPN login password spray with unusual characteristics
Sev: Low
