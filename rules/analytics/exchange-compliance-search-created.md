# Exchange compliance search created
Sev: Informational
Tactic: Collection (TA0009)
Tech: Email Collection (T1114)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-compliance-search-created

## Description

A user created an Exchange compliance search. This feature enables Administrators to search mailboxes in an organization.

## Attacker's goals

An attacker is searching mailboxes to access sensitive information.

## Investigative actions

Follow further actions done by the account. Check to see if the search contained sensitive information. Check if any data was exfiltrated after the search. Look for suspicious search terms.

## Variations (fields that differ from the rule above)

### Suspicious Exchange compliance search created
Sev: Low

**Description:**
A user created an Exchange compliance search. This feature enables Administrators to search mailboxes in an organization. The query contains potentially suspicious keywords, which could indicate an attempt of sensitive data collection.

### Exchange compliance search created for the first time
Sev: Low
