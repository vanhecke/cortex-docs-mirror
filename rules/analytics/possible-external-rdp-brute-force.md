# Possible external RDP Brute-Force
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Brute Force: Password Guessing (T1110.001)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-external-rdp-brute-force

## Description

Multiple failed remote logins originated from an external IP with at least one successful login. This may indicate a successful brute-force attack.

## Attacker's goals

The attacker attempts to gain access to the accounts.

## Investigative actions

If the source IP is an internal IP, adjust network IP ranges. Identify the user performing RDP and check that it is authorized. Check whether this IP has a malicious reputation. Reset the user's password. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### Possible external RDP Brute-Force on a Honey User Account
Sev: Medium

### Potential External Brute-Force via RDP on Sensitive User
Sev: Medium

**Description:**
Multiple failed remote logins from an external IP with a sensitive user and at least one successful login. This may indicate a successful brute-force attack.
