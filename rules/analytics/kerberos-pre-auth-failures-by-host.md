# Kerberos Pre-Auth Failures by Host
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Brute Force (T1110)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/kerberos-pre-auth-failures-by-host

## Description

The endpoint failed an unusual number of Kerberos pre-authentications (TGT requests) from at least three users when compared to its baseline. This can indicate a password-spraying attack.

## Attacker's goals

The attacker is attempting to gain an initial foothold in the domain using a list of valid users and a guessed password.

## Investigative actions

Verify whether the host that generated the alert is normally used by many users (for example, a terminal server). Verify any later authentication success for the user accounts referenced by the alert, as these can indicate the attacker managed to guess the credentials.
