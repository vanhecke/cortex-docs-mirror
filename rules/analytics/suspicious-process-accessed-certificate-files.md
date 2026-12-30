# Suspicious process accessed certificate files

ID: analytics/suspicious-process-accessed-certificate-files
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials (T1552), Steal or Forge Authentication Certificates (T1649)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A suspicious process accessed certificate files.

## Goal

Attackers may search for local certificate files for authentication, persistence or NTLM extraction.

## Response

See whether this was a legitimate action. Follow process/user activities.
