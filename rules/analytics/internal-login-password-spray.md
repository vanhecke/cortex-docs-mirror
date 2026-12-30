# Internal Login Password Spray

ID: analytics/internal-login-password-spray
Severity: Informational
Type: analytics
MITRE: Brute Force: Password Spraying (T1110.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

An abnormally high amount of user account login attempts were seen from a host within a short period of time. This may have resulted from a login password spray attack.

## Goal

An attacker may be attempting to gain unauthorized access to user accounts.

## Response

Check the amount of time in between each authentication attempt. Investigate the reason behind the login failures and if any accounts were locked out. Look for any successful authentication attempts and the ratio of login success versus login failures. Monitor for potential abuse of MFA on users who have successfully logged in.

## Variation 1: Suspicious intensive and short internal Login Password Spray

Name: Suspicious intensive and short internal Login Password Spray
Severity: Medium
Description: An abnormally high number of login attempts within a very short period of time and suspicious automated behavior.

## Variation 2: High-Volume Internal Password Spray Attack

Name: High-Volume Internal Password Spray Attack
Severity: Medium
Description: Over 500 user accounts failed to login within a short period of time.

## Variation 3: Internal Login Password Spray with many wrong password attempts

Name: Internal Login Password Spray with many wrong password attempts
Severity: Low
Description: An abnormally high amount of user account login attempts with wrong password were seen with a wrong password within a short period of time.

## Variation 4: Internal Login Password Spray attempt on local user

Name: Internal Login Password Spray attempt on local user
Severity: Low
Description: An abnormally high number of login attempts with the same username to different domains or local machines within a short period of time.

## Variation 5: Internal Login Password Spray on many users

Name: Internal Login Password Spray on many users
Severity: Low
