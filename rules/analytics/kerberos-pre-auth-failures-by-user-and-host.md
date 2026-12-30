# Kerberos Pre-Auth Failures by User and Host

ID: analytics/kerberos-pre-auth-failures-by-user-and-host
Severity: Informational
Type: analytics
MITRE: Brute Force (T1110)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

The user account on this host failed Kerberos pre-authentications (TGT requests) an unusual number of times. This can indicate a Kerberos brute-force attack.

## Goal

The attacker is attempting to guess the credentials for the user account.

## Response

Verify that the password for the account has not been changed recently, without updating the user or the program using it. Verify any later authentication success for the user accounts referenced by the alert, as these can indicate the attacker managed to guess the credentials.
