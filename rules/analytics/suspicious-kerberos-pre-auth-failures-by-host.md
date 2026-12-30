# Suspicious Kerberos Pre-Auth Failures by Host

ID: analytics/suspicious-kerberos-pre-auth-failures-by-host
Severity: Low
Type: analytics
MITRE: Brute Force: Password Spraying (T1110.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

An endpoint failed unusual number of Kerberos pre-authentications (TGT requests) which may indicate a password-spraying attack.

## Goal

The attacker is attempting to gain an initial foothold in the domain using a list of valid users and a guessed password.

## Response

Identify the source host from which the failed logons originated, by making sure the IP is not a shared address. Review source host activity to detect any additional suspicious or lateral movement behavior. Correlate successful logons from the source host to identify potential account compromises following the failed attempts.
