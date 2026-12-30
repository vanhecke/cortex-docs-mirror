# External user started a Microsoft Teams conversation

ID: analytics/external-user-started-a-microsoft-teams-conversation
Severity: Informational
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

An external user started a Microsoft Teams conversation with users in the organization.

## Goal

Attackers may leverage Microsoft Teams to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Response

Confirm that the tenant and user are authorized to start a conversation with users in the organization. Verify the content of the conversation and validate that there is no phishing attempt being made. Inspect links and URLs that might have been sent in the conversation. Check external domain reputation. Review past communication from the external user. Follow further actions done by the account.

## Variation 1: An external user started multiple conversations in Microsoft Teams with suspicious chat names

Name: An external user started multiple conversations in Microsoft Teams with suspicious chat names
Severity: Low

## Variation 2: An external user started a conversation in Microsoft Teams with a suspicious user or chat name

Name: An external user started a conversation in Microsoft Teams with a suspicious user or chat name
Severity: Low

## Variation 3: An external user started multiple conversations in Microsoft Teams

Name: An external user started multiple conversations in Microsoft Teams
Severity: Low

## Variation 4: External user started a Microsoft Teams conversation with suspicious characteristics

Name: External user started a Microsoft Teams conversation with suspicious characteristics
Severity: Low

## Variation 5: External user started a Microsoft Teams conversation and sent a message

Name: External user started a Microsoft Teams conversation and sent a message

## Variation 6: An external user started conversations in Microsoft Teams with many internal users

Name: An external user started conversations in Microsoft Teams with many internal users
