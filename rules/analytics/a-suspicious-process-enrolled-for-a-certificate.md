# A suspicious process enrolled for a certificate

ID: analytics/a-suspicious-process-enrolled-for-a-certificate
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials (T1552), Steal or Forge Authentication Certificates (T1649)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Tags: Active Directory Certificate Services Analytics

A suspicious process enrolled for a certificate.

## Goal

Attackers may authenticate as users using a certificate. If a policy is configured with permissive options, the attacker can authenticate as a user with high privileges.

## Response

See whether this was a legitimate action. Follow process/user activities. Check for suspicious certificate authentications.

## Variation 1: An unsigned suspicious process enrolled for a certificate

Name: An unsigned suspicious process enrolled for a certificate
Severity: Medium
Description: An unsigned suspicious process enrolled for a certificate.
