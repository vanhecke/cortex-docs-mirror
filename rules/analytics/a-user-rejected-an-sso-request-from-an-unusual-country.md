# A user rejected an SSO request from an unusual country
Sev: Low
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: Okta Audit Log
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-rejected-an-sso-request-from-an-unusual-country

## Description

A user rejected an SSO authentication request from an abnormal country.

## Attacker's goals

An attacker is attempting to gain access to an account secured with MFA.

## Investigative actions

Verify the reject cause of the MFA attempts. Check to see if the user has successfully authenticated around the time of the alert, and confirm it's a legitimate login. Verify the authentication attempt from the rare country is benign.
