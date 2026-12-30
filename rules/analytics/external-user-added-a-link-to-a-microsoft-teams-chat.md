# External user added a link to a Microsoft Teams chat

ID: analytics/external-user-added-a-link-to-a-microsoft-teams-chat
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

An external user added a link to a Microsoft Teams chat.

## Goal

Attackers may leverage Microsoft Teams to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Response

Confirm that the external tenant and user are authorized to share links or files with users in the organization. Verify the content of the conversation and validate that there is no phishing attempt being made. Inspect links and URLs that have been sent in the conversation. Evaluate the external domain reputation. Review past communication from the external user. Follow further actions done by the account.

## Variation 1: An external user sent a link via Microsoft Teams with suspicious parameters

Name: An external user sent a link via Microsoft Teams with suspicious parameters
Severity: Low
Description: An external user sent a link with suspicious parameters in a Microsoft Teams conversation.

## Variation 2: External user added a link to a Microsoft Teams chat with suspicious characteristics

Name: External user added a link to a Microsoft Teams chat with suspicious characteristics
Severity: Low
