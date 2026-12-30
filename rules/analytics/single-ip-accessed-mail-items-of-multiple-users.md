# Single IP accessed mail items of multiple users

ID: analytics/single-ip-accessed-mail-items-of-multiple-users
Severity: Informational
Type: analytics
MITRE: Email Collection: Remote Email Collection (T1114.002)
Tactics: Collection (TA0009)
Data sources: Office 365 Audit
Modules: Identity Threat Module, Email
Tags: Extortion

A single caller IP accessed Exchange mail items belonging to multiple distinct users within a short time window. This pattern indicates mailbox harvesting from a shared attacker vantage point (VPS or AiTM box).

## Goal

An adversary may use a single IP address to access mail items across multiple user accounts, which can aid in the centralized collection and bulk exfiltration of organizational email data.

## Response

Pivot on the caller IP across all SaaS audit logs and review every session originated from it. For each impacted user, look for fresh OAuth grants, new inbox rules, MFA enrolment changes and anomalous logins. Check the IP reputation in SPUR/threat-intel and revoke active sessions for the affected users.

## Variation 1: Single IP accessed mail items of multiple users with suspicious characteristics

Name: Single IP accessed mail items of multiple users with suspicious characteristics
Severity: Low
Description: A single caller IP accessed Exchange mail items belonging to multiple distinct users within a short window, and the IP address contributed additional suspicious characteristics (e.g., unmanaged or risky caller IP, anomalous country or ASN for these users).
