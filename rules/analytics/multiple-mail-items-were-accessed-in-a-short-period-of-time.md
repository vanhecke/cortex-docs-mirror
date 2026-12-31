# Multiple mail items were accessed in a short period of time
Sev: Informational
Tactic: Collection (TA0009)
Tech: Email Collection: Remote Email Collection (T1114.002)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, Email
Tags: Extortion
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-mail-items-were-accessed-in-a-short-period-of-time

## Description

A single caller IP read mail items from a single mailbox an unusually high number of times within a short time window.

## Attacker's goals

An adversary may rapidly access multiple mail items within a short period of time, which can aid in the bulk exfiltration of sensitive email content from a compromised mailbox.

## Investigative actions

Review the sessions originated from the caller IP address. Inspect the user for fresh OAuth grants, new inbox rules, MFA enrolment changes and anomalous logins. Check the IP reputation and revoke active sessions for the user.

## Variations (fields that differ from the rule above)

### Multiple mail items were accessed in a short period of time with anomalous properties
Sev: Low

**Description:**
A single caller IP read mail items from a single mailbox at an unusually high rate, and the IP address contributed additional anomaly signals (e.g., unmanaged or risky caller IP, anomalous country or ASN for this user).
