# A user logged in from an abnormal country or ASN

ID: analytics/a-user-logged-in-from-an-abnormal-country-or-asn
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: XDR Agent
Modules: Identity Analytics

A user logged in from an unusual country or ASN. This may indicate that the account was compromised.

## Goal

Gain user-account credentials.

## Response

Check if the user is currently located in the aforementioned country. Check for any other suspicious activity related to the account. Check other ASNs and Countries that the user logged in from. Look for additional login attempts.

## Variation 1: A service account successfully logged in from a new country or ASN

Name: A service account successfully logged in from a new country or ASN
Severity: Low
Description: A service account successfully logged in to an internet facing server from an unusual country or ASN. This may indicate that the account was compromised.
