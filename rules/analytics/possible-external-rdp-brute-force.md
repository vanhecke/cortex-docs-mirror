# Possible external RDP Brute-Force

ID: analytics/possible-external-rdp-brute-force
Severity: Low
Type: analytics
MITRE: Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

Multiple failed remote logins originated from an external IP with at least one successful login. This may indicate a successful brute-force attack.

## Goal

The attacker attempts to gain access to the accounts.

## Response

If the source IP is an internal IP, adjust network IP ranges. Identify the user performing RDP and check that it is authorized. Check whether this IP has a malicious reputation. Reset the user's password. Follow further actions done by the user.

## Variation 1: Possible external RDP Brute-Force on a Honey User Account

Name: Possible external RDP Brute-Force on a Honey User Account
Severity: Medium

## Variation 2: Potential External Brute-Force via RDP on Sensitive User

Name: Potential External Brute-Force via RDP on Sensitive User
Severity: Medium
Description: Multiple failed remote logins from an external IP with a sensitive user and at least one successful login. This may indicate a successful brute-force attack.
