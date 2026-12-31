# Single IP accessed mail items of multiple users
Sev: Informational
Tactic: Collection (TA0009)
Tech: Email Collection: Remote Email Collection (T1114.002)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, Email
Tags: Extortion
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/single-ip-accessed-mail-items-of-multiple-users

## Description

A single caller IP accessed Exchange mail items belonging to multiple distinct users within a short time window. This pattern indicates mailbox harvesting from a shared attacker vantage point (VPS or AiTM box).

## Attacker's goals

An adversary may use a single IP address to access mail items across multiple user accounts, which can aid in the centralized collection and bulk exfiltration of organizational email data.

## Investigative actions

Pivot on the caller IP across all SaaS audit logs and review every session originated from it. For each impacted user, look for fresh OAuth grants, new inbox rules, MFA enrolment changes and anomalous logins. Check the IP reputation in SPUR/threat-intel and revoke active sessions for the affected users.

## Variations (fields that differ from the rule above)

### Single IP accessed mail items of multiple users with suspicious characteristics
Sev: Low

**Description:**
A single caller IP accessed Exchange mail items belonging to multiple distinct users within a short window, and the IP address contributed additional suspicious characteristics (e.g., unmanaged or risky caller IP, anomalous country or ASN for these users).
