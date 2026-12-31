# PowerShell pfx certificate extraction
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/powershell-pfx-certificate-extraction

## Description

PowerShell was used to extract a pfx certificate file.

## Attacker's goals

Attackers may export certificates to .pfx files to use them for authentication, persistence or NTLM extraction.

## Investigative actions

Check if the pfx creation is legitimate for the user (Testing, IT, etc.). Follow further actions done by the user (ex. authentication using certificates).

## Variations (fields that differ from the rule above)

### Suspicious PowerShell pfx certificate extraction
Sev: Low

**Description:**
A user used PowerShell to extract a pfx certificate file.
