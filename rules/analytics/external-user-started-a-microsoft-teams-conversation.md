# External user started a Microsoft Teams conversation
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/external-user-started-a-microsoft-teams-conversation

## Description

An external user started a Microsoft Teams conversation with users in the organization.

## Attacker's goals

Attackers may leverage Microsoft Teams to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Investigative actions

Confirm that the tenant and user are authorized to start a conversation with users in the organization. Verify the content of the conversation and validate that there is no phishing attempt being made. Inspect links and URLs that might have been sent in the conversation. Check external domain reputation. Review past communication from the external user. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### An external user started multiple conversations in Microsoft Teams with suspicious chat names
Sev: Low

### An external user started a conversation in Microsoft Teams with a suspicious user or chat name
Sev: Low

### An external user started multiple conversations in Microsoft Teams
Sev: Low

### External user started a Microsoft Teams conversation with suspicious characteristics
Sev: Low

### External user started a Microsoft Teams conversation and sent a message

### An external user started conversations in Microsoft Teams with many internal users
