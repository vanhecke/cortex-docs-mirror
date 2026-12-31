# A machine certificate was issued with a mismatch
Sev: Medium
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-machine-certificate-was-issued-with-a-mismatch

## Description

A machine certificate was issued with a mismatch between the requester and the subject.

## Attacker's goals

An attacker may attempt to exploit the Active Directory Certificate Services to escalate privileges to a domain controller machine account.

## Investigative actions

Check who owns the certificate requester account. Check if the requester DNS name attribute was changed recently. Investigate actions done by the requester and its owner. Check for possible DCSync alerts.
