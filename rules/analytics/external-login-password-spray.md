# External Login Password Spray
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Brute Force: Password Spraying (T1110.003)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/external-login-password-spray

## Description

An abnormally high amount of user account login attempts were seen on a host within a short period of time. This may have resulted from a login password spray attack.

## Attacker's goals

An attacker may be attempting to gain unauthorized access to user accounts.

## Investigative actions

Check the amount of time in between each login attempt. Investigate the reason behind the login failures and if any accounts were locked out. Look for any successful login attempts and the ratio of login success versus login failures.

## Variations (fields that differ from the rule above)

### External Login Password Spray Involving a Honey User
Sev: Medium

### External Login Password Spray from Multiple Source Hosts

### Successful External Login Password Spray on a Domain Controller
Sev: Medium

**Description:**
An abnormally high amount of user account login attempts were seen on a domain controller within a short period of time.

### Successful External Login Password Spray on a sensitive server
Sev: Medium

**Description:**
An abnormally high amount of user account login attempts were seen on a sensitive server within a short period of time.

### Successful External Login Password Spray
Sev: Low

### External Login Password Spray on a Domain Controller
Sev: Low

**Description:**
An abnormally high amount of user account login attempts were seen on a domain controller within a short period of time.
