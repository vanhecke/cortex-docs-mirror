# External user added a link to a Microsoft Teams chat
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/external-user-added-a-link-to-a-microsoft-teams-chat

## Description

An external user added a link to a Microsoft Teams chat.

## Attacker's goals

Attackers may leverage Microsoft Teams to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Investigative actions

Confirm that the external tenant and user are authorized to share links or files with users in the organization. Verify the content of the conversation and validate that there is no phishing attempt being made. Inspect links and URLs that have been sent in the conversation. Evaluate the external domain reputation. Review past communication from the external user. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### An external user sent a link via Microsoft Teams with suspicious parameters
Sev: Low

**Description:**
An external user sent a link with suspicious parameters in a Microsoft Teams conversation.

### External user added a link to a Microsoft Teams chat with suspicious characteristics
Sev: Low
