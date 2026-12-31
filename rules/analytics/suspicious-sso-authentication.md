# Suspicious SSO authentication
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: Okta
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-sso-authentication

## Description

A suspicious SSO authentication was made by a user.

## Attacker's goals

Achieve initial access to a company's resources.

## Investigative actions

See whether this was a legitimate action. Review the external IP/domain involved in the alert. Contact the user whose account is being accessed and verify that they are actually attempting to log in. Check if the login attempt is coming from an unfamiliar location or device. Look for unusual login patterns, such as login attempts at odd hours. Monitor the user's account for further unusual activity.

## Variations (fields that differ from the rule above)

### Successful SSO authentication with suspicious characteristics
Sev: Medium

**Description:**
A user successfully accessed SSO with some suspicious characteristics that flagged this login attempt as a suspicious login.

### SSO authentication attempt with suspicious characteristics
Sev: Low

**Description:**
A user accessed SSO with some suspicious characteristics that flagged this login attempt as a suspicious login.
