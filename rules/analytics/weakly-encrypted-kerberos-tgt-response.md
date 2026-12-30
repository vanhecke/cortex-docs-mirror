# Weakly-Encrypted Kerberos TGT Response

ID: analytics/weakly-encrypted-kerberos-tgt-response
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process: Domain Controller Authentication (T1556.001)
Tactics: Credential Access (TA0006), Persistence (TA0003), Defense Impairment (TA0112)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

A weakly encrypted Kerberos TGT was issued by a domain controller. The encryption type is abnormal for this DC and results in a TGT that is easier to crack. This behavior may indicate a Skeleton Key attack.

## Goal

Manipulate the domain controller authentication process to bypass standard authentication and gain access to hosts and resources in environments relying on single-factor authentication.

## Response

Identify the user or entity that requested the TGT during the alert timeframe. Determine whether a legitimate service or application requested weak Kerberos encryption. Verify whether the domain controller is patched against the Skeleton Key vulnerability (CVE-2016-1567).

## Variation 1: Abnormal Weakly-Encrypted Kerberos TGT Response

Name: Abnormal Weakly-Encrypted Kerberos TGT Response
Severity: Low
