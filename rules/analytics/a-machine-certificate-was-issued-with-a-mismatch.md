# A machine certificate was issued with a mismatch

ID: analytics/a-machine-certificate-was-issued-with-a-mismatch
Severity: Medium
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A machine certificate was issued with a mismatch between the requester and the subject.

## Goal

An attacker may attempt to exploit the Active Directory Certificate Services to escalate privileges to a domain controller machine account.

## Response

Check who owns the certificate requester account. Check if the requester DNS name attribute was changed recently. Investigate actions done by the requester and its owner. Check for possible DCSync alerts.
