# A user logged in at an unusual time via SSO

ID: analytics/a-user-logged-in-at-an-unusual-time-via-sso
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Stealth (TA0005)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A user connected via SSO on a day and hour that is unusual for this user. This may indicate that the account was compromised.

## Goal

An attacker is attempting to evade detection.

## Response

Check the login of the user. Check further actions done by the account (e.g. creating files in suspicious locations, creating users, elevating permissions, etc.). Check if the user accessing remote resources or connecting to other services. Check if the user is logging in from an unusual time zone while traveling. Check if the user usually logs in from this country.

## Variation 1: Google Workspace - A user logged in at an unusual time via SSO

Name: Google Workspace - A user logged in at an unusual time via SSO
