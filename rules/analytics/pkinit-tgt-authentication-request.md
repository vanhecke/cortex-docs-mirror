# PKINIT TGT authentication request
Sev: Informational
Tactic: Lateral Movement (TA0008); Privilege Escalation (TA0004)
Tech: Use Alternate Authentication Material (T1550); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/pkinit-tgt-authentication-request

## Description

A Kerberos TGT was requested using PKINIT. This may indicate an attack on Active Directory Certificate Services (AD CS), such as shadow credential exploitation or certificate-based authentication abuse.

## Attacker's goals

Gain unauthorized access to high-privilege accounts by abusing certificate-based authentication mechanisms.

## Investigative actions

Verify if Windows Hello for Business (WHfB) is deployed and actively used in the environment, as it may explain the PKINIT activity. Inspect the Key Credentials attribute of the target account for recent modifications. Review associated service tickets or lateral movement activities tied to the target account. Investigate unusual certificate issuance or PKI activities.

## Variations (fields that differ from the rule above)

### Suspicious PKINIT TGT authentication request
Sev: Medium

### Abnormal PKINIT TGT authentication request
Sev: Low
