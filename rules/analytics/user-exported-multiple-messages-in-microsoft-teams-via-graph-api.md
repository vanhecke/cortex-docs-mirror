# User exported multiple messages in Microsoft Teams via Graph API
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories: Messaging Applications (T1213.005)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-exported-multiple-messages-in-microsoft-teams-via-graph-api

## Description

A user exported multiple messages in Microsoft Teams via Graph API.

## Attacker's goals

Attackers may leverage messages extraction from Microsoft Teams to collect sensitive data.

## Investigative actions

Confirm that the exported messages were extracted from a certified and trusted entity. Determine if it is within the user's role to extract messages from Microsoft Teams. Follow further actions done by the account and validate that the exported conversations were not sent to an untrusted entity.

## Variations (fields that differ from the rule above)

### User exported multiple chats in Microsoft Teams via Graph API
Sev: Low

### User exported multiple messages in Microsoft Teams via Graph API by a privileged user for the first time
Sev: Low

### User exported multiple messages in Microsoft Teams via Graph API from a first seen ASN
Sev: Low

### User exported multiple messages in Microsoft Teams via Graph API with suspicious characteristics
Sev: Low
