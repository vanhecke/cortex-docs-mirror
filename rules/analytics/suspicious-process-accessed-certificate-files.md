# Suspicious process accessed certificate files
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552); Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-process-accessed-certificate-files

## Description

A suspicious process accessed certificate files.

## Attacker's goals

Attackers may search for local certificate files for authentication, persistence or NTLM extraction.

## Investigative actions

See whether this was a legitimate action. Follow process/user activities.
