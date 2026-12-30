# Unusual CertLog Remote File Write

ID: analytics/unusual-certlog-remote-file-write
Severity: Low
Type: analytics_bioc
MITRE: Steal or Forge Authentication Certificates (T1649)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A remote host wrote to a certificate log file via RPC over SMB, which may indicate the use of an AD CS attack tool like Certipy. This behavior is commonly associated with certificate-based authentication attacks.

## Goal

An attacker may be attempting to exploit AD CS misconfigurations and obtain forged authentication certificates for privilege escalation or persistence.

## Response

Determine whether this was a legitimate certificate request or an unauthorized write operation. Review logs for preceding and subsequent authentication attempts. Investigate the remote host for any suspicious activity. Identify any subsequent Kerberos ticket usage, such as forging or relaying attacks.

## Variation 1: Suspicious CertLog Remote File Write

Name: Suspicious CertLog Remote File Write
Severity: Medium
