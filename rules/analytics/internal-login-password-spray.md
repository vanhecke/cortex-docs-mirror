# Internal Login Password Spray
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Brute Force: Password Spraying (T1110.003)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/internal-login-password-spray

## Description

An abnormally high amount of user account login attempts were seen from a host within a short period of time. This may have resulted from a login password spray attack.

## Attacker's goals

An attacker may be attempting to gain unauthorized access to user accounts.

## Investigative actions

Check the amount of time in between each authentication attempt. Investigate the reason behind the login failures and if any accounts were locked out. Look for any successful authentication attempts and the ratio of login success versus login failures. Monitor for potential abuse of MFA on users who have successfully logged in.

## Variations (fields that differ from the rule above)

### Suspicious intensive and short internal Login Password Spray
Sev: Medium

**Description:**
An abnormally high number of login attempts within a very short period of time and suspicious automated behavior.

### High-Volume Internal Password Spray Attack
Sev: Medium

**Description:**
Over 500 user accounts failed to login within a short period of time.

### Internal Login Password Spray with many wrong password attempts
Sev: Low

**Description:**
An abnormally high amount of user account login attempts with wrong password were seen with a wrong password within a short period of time.

### Internal Login Password Spray attempt on local user
Sev: Low

**Description:**
An abnormally high number of login attempts with the same username to different domains or local machines within a short period of time.

### Internal Login Password Spray on many users
Sev: Low
