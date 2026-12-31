# A new Azure email domain verification was requested
Sev: Informational
Tactic: Resource Development (TA0042)
Tech: Compromise Accounts: Email Accounts (T1586.002)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-new-azure-email-domain-verification-was-requested

## Description

A new Azure email domain verification was requested.

## Attacker's goals

Use an existing domain to launch phishing attacks from your environment.

## Investigative actions

Check if you recognize the added email domain.

## Variations (fields that differ from the rule above)

### A new Azure email domain verification was requested by an unusual identity
Sev: Low

**Description:**
A new Azure email domain verification was requested. The identity was not seen performing operations on this resource type in the last 30 days.
