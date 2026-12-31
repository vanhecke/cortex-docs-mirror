# Kerberos Pre-Auth Failures by User and Host
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Brute Force (T1110)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/kerberos-pre-auth-failures-by-user-and-host

## Description

The user account on this host failed Kerberos pre-authentications (TGT requests) an unusual number of times. This can indicate a Kerberos brute-force attack.

## Attacker's goals

The attacker is attempting to guess the credentials for the user account.

## Investigative actions

Verify that the password for the account has not been changed recently, without updating the user or the program using it. Verify any later authentication success for the user accounts referenced by the alert, as these can indicate the attacker managed to guess the credentials.
