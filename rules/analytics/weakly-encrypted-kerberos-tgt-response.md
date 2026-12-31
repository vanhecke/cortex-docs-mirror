# Weakly-Encrypted Kerberos TGT Response
Sev: Informational
Tactic: Credential Access (TA0006); Persistence (TA0003); Defense Impairment (TA0112)
Tech: Modify Authentication Process: Domain Controller Authentication (T1556.001)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/weakly-encrypted-kerberos-tgt-response

## Description

A weakly encrypted Kerberos TGT was issued by a domain controller. The encryption type is abnormal for this DC and results in a TGT that is easier to crack. This behavior may indicate a Skeleton Key attack.

## Attacker's goals

Manipulate the domain controller authentication process to bypass standard authentication and gain access to hosts and resources in environments relying on single-factor authentication.

## Investigative actions

Identify the user or entity that requested the TGT during the alert timeframe. Determine whether a legitimate service or application requested weak Kerberos encryption. Verify whether the domain controller is patched against the Skeleton Key vulnerability (CVE-2016-1567).

## Variations (fields that differ from the rule above)

### Abnormal Weakly-Encrypted Kerberos TGT Response
Sev: Low
