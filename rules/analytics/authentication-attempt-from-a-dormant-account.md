# Authentication Attempt From a Dormant Account

ID: analytics/authentication-attempt-from-a-dormant-account
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Stealth (TA0005)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

A dormant user account tried to authenticate to a service using a TGS after having been unused for a year or more. This may indicate the account is misused by an attacker.

## Goal

Use a compromised user account that has not been used in a long time and therefore less likely to be noticed.

## Response

See whether the service authentication was successful. Confirm that the activity is benign (e.g. the user returned from a long leave of absence). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory.

## Variation 1: Authentication Attempt From a Dormant Account to a sensitive server

Name: Authentication Attempt From a Dormant Account to a sensitive server
Severity: Low
Description: A dormant user account tried to authenticate to a service using a TGS after having been unused for a year or more. This may indicate the account is misused by an attacker on a sensitive server.
