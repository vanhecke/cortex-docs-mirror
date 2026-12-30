# PowerShell pfx certificate extraction

ID: analytics/powershell-pfx-certificate-extraction
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Active Directory Certificate Services Analytics

PowerShell was used to extract a pfx certificate file.

## Goal

Attackers may export certificates to .pfx files to use them for authentication, persistence or NTLM extraction.

## Response

Check if the pfx creation is legitimate for the user (Testing, IT, etc.). Follow further actions done by the user (ex. authentication using certificates).

## Variation 1: Suspicious PowerShell pfx certificate extraction

Name: Suspicious PowerShell pfx certificate extraction
Severity: Low
Description: A user used PowerShell to extract a pfx certificate file.
