# A user rejected an SSO request from an unusual country

ID: analytics/a-user-rejected-an-sso-request-from-an-unusual-country
Severity: Low
Type: analytics
MITRE: Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: Okta Audit Log
Modules: Identity Analytics

A user rejected an SSO authentication request from an abnormal country.

## Goal

An attacker is attempting to gain access to an account secured with MFA.

## Response

Verify the reject cause of the MFA attempts. Check to see if the user has successfully authenticated around the time of the alert, and confirm it's a legitimate login. Verify the authentication attempt from the rare country is benign.
