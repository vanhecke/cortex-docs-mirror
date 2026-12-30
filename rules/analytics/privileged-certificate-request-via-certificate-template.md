# Privileged certificate request via certificate template

ID: analytics/privileged-certificate-request-via-certificate-template
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A privileged certificate was requested via certificate template.

## Goal

An attacker may attempt to exploit the Active Directory Certificate Services to escalate privileges to a domain controller or privileged account.

## Response

Check if this is a legitimate certificate request. Check if the certificate issued was used to request a Kerberos ticket. Investigate actions done with the issued certificate and its owner. Check for possible NTLM relay alerts.

## Variation 1: Suspicious privileged certificate request denied via certificate template

Name: Suspicious privileged certificate request denied via certificate template
Severity: Medium
Description: A suspicious privileged certificate request was denied via certificate template.

## Variation 2: Suspicious privileged certificate request via certificate template

Name: Suspicious privileged certificate request via certificate template
Severity: Low
Description: A suspicious privileged certificate was requested via certificate template.
