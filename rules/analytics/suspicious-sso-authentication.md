# Suspicious SSO authentication

ID: analytics/suspicious-sso-authentication
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: Okta
Modules: Identity Analytics

A suspicious SSO authentication was made by a user.

## Goal

Achieve initial access to a company's resources.

## Response

See whether this was a legitimate action. Review the external IP/domain involved in the alert. Contact the user whose account is being accessed and verify that they are actually attempting to log in. Check if the login attempt is coming from an unfamiliar location or device. Look for unusual login patterns, such as login attempts at odd hours. Monitor the user's account for further unusual activity.

## Variation 1: Successful SSO authentication with suspicious characteristics

Name: Successful SSO authentication with suspicious characteristics
Severity: Medium
Description: A user successfully accessed SSO with some suspicious characteristics that flagged this login attempt as a suspicious login.

## Variation 2: SSO authentication attempt with suspicious characteristics

Name: SSO authentication attempt with suspicious characteristics
Severity: Low
Description: A user accessed SSO with some suspicious characteristics that flagged this login attempt as a suspicious login.
