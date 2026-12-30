# External Login Password Spray

ID: analytics/external-login-password-spray
Severity: Informational
Type: analytics
MITRE: Brute Force: Password Spraying (T1110.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

An abnormally high amount of user account login attempts were seen on a host within a short period of time. This may have resulted from a login password spray attack.

## Goal

An attacker may be attempting to gain unauthorized access to user accounts.

## Response

Check the amount of time in between each login attempt. Investigate the reason behind the login failures and if any accounts were locked out. Look for any successful login attempts and the ratio of login success versus login failures.

## Variation 1: External Login Password Spray Involving a Honey User

Name: External Login Password Spray Involving a Honey User
Severity: Medium

## Variation 2: External Login Password Spray from Multiple Source Hosts

Name: External Login Password Spray from Multiple Source Hosts

## Variation 3: Successful External Login Password Spray on a Domain Controller

Name: Successful External Login Password Spray on a Domain Controller
Severity: Medium
Description: An abnormally high amount of user account login attempts were seen on a domain controller within a short period of time.

## Variation 4: Successful External Login Password Spray on a sensitive server

Name: Successful External Login Password Spray on a sensitive server
Severity: Medium
Description: An abnormally high amount of user account login attempts were seen on a sensitive server within a short period of time.

## Variation 5: Successful External Login Password Spray

Name: Successful External Login Password Spray
Severity: Low

## Variation 6: External Login Password Spray on a Domain Controller

Name: External Login Password Spray on a Domain Controller
Severity: Low
Description: An abnormally high amount of user account login attempts were seen on a domain controller within a short period of time.
