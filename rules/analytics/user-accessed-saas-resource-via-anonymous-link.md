# User accessed SaaS resource via anonymous link
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Cloud Storage (T1530)
ReqData: Google Workspace Audit Logs; Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-accessed-saas-resource-via-anonymous-link

## Description

A user accessed a SaaS resource via an anonymous link.

## Attacker's goals

An attacker is attempting to collect sensitive data.

## Investigative actions

Check the IP address from which the access originated. Examine the file that was accessed for any sensitive indicators. Follow further actions taken, such as downloading files.

## Variations (fields that differ from the rule above)

### External user accessed a sensitive SaaS file via anonymous link
Sev: Low

**Description:**
An external user accessed a sensitive SaaS file via an anonymous link.

### User accessed a public Google Drive document

**Description:**
A user accessed a Google Drive document that is public on the web.
