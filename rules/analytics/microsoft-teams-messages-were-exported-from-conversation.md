# Microsoft Teams messages were exported from conversation
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories: Messaging Applications (T1213.005)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-teams-messages-were-exported-from-conversation

## Description

Microsoft Teams messages were exported from conversation.

## Attacker's goals

Attackers may leverage message extraction from Microsoft Teams to obtain valuable information.

## Investigative actions

Confirm that the exported messages were extracted from a certified and trusted entity. Determine if it is within the user's role to extract messages from Microsoft Teams. Follow further actions done by the account and validate that the exported conversations were not sent to an untrusted entity.

## Variations (fields that differ from the rule above)

### Microsoft Teams messages were exported from conversation by a privileged user for the first time
Sev: Low

### Microsoft Teams messages were exported from conversation with suspicious characteristics
Sev: Low
