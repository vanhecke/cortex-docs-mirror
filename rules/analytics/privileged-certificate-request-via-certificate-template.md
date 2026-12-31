# Privileged certificate request via certificate template
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/privileged-certificate-request-via-certificate-template

## Description

A privileged certificate was requested via certificate template.

## Attacker's goals

An attacker may attempt to exploit the Active Directory Certificate Services to escalate privileges to a domain controller or privileged account.

## Investigative actions

Check if this is a legitimate certificate request. Check if the certificate issued was used to request a Kerberos ticket. Investigate actions done with the issued certificate and its owner. Check for possible NTLM relay alerts.

## Variations (fields that differ from the rule above)

### Suspicious privileged certificate request denied via certificate template
Sev: Medium

**Description:**
A suspicious privileged certificate request was denied via certificate template.

### Suspicious privileged certificate request via certificate template
Sev: Low

**Description:**
A suspicious privileged certificate was requested via certificate template.
