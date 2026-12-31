# Suspicious Kerberos Pre-Auth Failures by Host
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Brute Force: Password Spraying (T1110.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-kerberos-pre-auth-failures-by-host

## Description

An endpoint failed unusual number of Kerberos pre-authentications (TGT requests) which may indicate a password-spraying attack.

## Attacker's goals

The attacker is attempting to gain an initial foothold in the domain using a list of valid users and a guessed password.

## Investigative actions

Identify the source host from which the failed logons originated, by making sure the IP is not a shared address. Review source host activity to detect any additional suspicious or lateral movement behavior. Correlate successful logons from the source host to identify potential account compromises following the failed attempts.
