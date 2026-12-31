# A suspicious process enrolled for a certificate
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552); Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-suspicious-process-enrolled-for-a-certificate

## Description

A suspicious process enrolled for a certificate.

## Attacker's goals

Attackers may authenticate as users using a certificate. If a policy is configured with permissive options, the attacker can authenticate as a user with high privileges.

## Investigative actions

See whether this was a legitimate action. Follow process/user activities. Check for suspicious certificate authentications.

## Variations (fields that differ from the rule above)

### An unsigned suspicious process enrolled for a certificate
Sev: Medium

**Description:**
An unsigned suspicious process enrolled for a certificate.
