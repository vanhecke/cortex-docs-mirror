# A user logged in from an abnormal country or ASN
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-logged-in-from-an-abnormal-country-or-asn

## Description

A user logged in from an unusual country or ASN. This may indicate that the account was compromised.

## Attacker's goals

Gain user-account credentials.

## Investigative actions

Check if the user is currently located in the aforementioned country. Check for any other suspicious activity related to the account. Check other ASNs and Countries that the user logged in from. Look for additional login attempts.

## Variations (fields that differ from the rule above)

### A service account successfully logged in from a new country or ASN
Sev: Low

**Description:**
A service account successfully logged in to an internet facing server from an unusual country or ASN. This may indicate that the account was compromised.
