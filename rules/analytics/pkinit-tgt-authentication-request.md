# PKINIT TGT authentication request

ID: analytics/pkinit-tgt-authentication-request
Severity: Informational
Type: analytics_bioc
MITRE: Use Alternate Authentication Material (T1550), Valid Accounts (T1078)
Tactics: Lateral Movement (TA0008), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A Kerberos TGT was requested using PKINIT. This may indicate an attack on Active Directory Certificate Services (AD CS), such as shadow credential exploitation or certificate-based authentication abuse.

## Goal

Gain unauthorized access to high-privilege accounts by abusing certificate-based authentication mechanisms.

## Response

Verify if Windows Hello for Business (WHfB) is deployed and actively used in the environment, as it may explain the PKINIT activity. Inspect the Key Credentials attribute of the target account for recent modifications. Review associated service tickets or lateral movement activities tied to the target account. Investigate unusual certificate issuance or PKI activities.

## Variation 1: Suspicious PKINIT TGT authentication request

Name: Suspicious PKINIT TGT authentication request
Severity: Medium

## Variation 2: Abnormal PKINIT TGT authentication request

Name: Abnormal PKINIT TGT authentication request
Severity: Low
