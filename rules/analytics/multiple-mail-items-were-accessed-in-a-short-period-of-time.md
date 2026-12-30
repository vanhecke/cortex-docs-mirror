# Multiple mail items were accessed in a short period of time

ID: analytics/multiple-mail-items-were-accessed-in-a-short-period-of-time
Severity: Informational
Type: analytics
MITRE: Email Collection: Remote Email Collection (T1114.002)
Tactics: Collection (TA0009)
Data sources: Office 365 Audit
Modules: Identity Threat Module, Email
Tags: Extortion

A single caller IP read mail items from a single mailbox an unusually high number of times within a short time window.

## Goal

An adversary may rapidly access multiple mail items within a short period of time, which can aid in the bulk exfiltration of sensitive email content from a compromised mailbox.

## Response

Review the sessions originated from the caller IP address. Inspect the user for fresh OAuth grants, new inbox rules, MFA enrolment changes and anomalous logins. Check the IP reputation and revoke active sessions for the user.

## Variation 1: Multiple mail items were accessed in a short period of time with anomalous properties

Name: Multiple mail items were accessed in a short period of time with anomalous properties
Severity: Low
Description: A single caller IP read mail items from a single mailbox at an unusually high rate, and the IP address contributed additional anomaly signals (e.g., unmanaged or risky caller IP, anomalous country or ASN for this user).
