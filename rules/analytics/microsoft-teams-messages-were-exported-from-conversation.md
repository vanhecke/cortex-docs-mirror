# Microsoft Teams messages were exported from conversation

ID: analytics/microsoft-teams-messages-were-exported-from-conversation
Severity: Informational
Type: analytics_bioc
MITRE: Data from Information Repositories: Messaging Applications (T1213.005)
Tactics: Collection (TA0009)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

Microsoft Teams messages were exported from conversation.

## Goal

Attackers may leverage message extraction from Microsoft Teams to obtain valuable information.

## Response

Confirm that the exported messages were extracted from a certified and trusted entity. Determine if it is within the user's role to extract messages from Microsoft Teams. Follow further actions done by the account and validate that the exported conversations were not sent to an untrusted entity.

## Variation 1: Microsoft Teams messages were exported from conversation by a privileged user for the first time

Name: Microsoft Teams messages were exported from conversation by a privileged user for the first time
Severity: Low

## Variation 2: Microsoft Teams messages were exported from conversation with suspicious characteristics

Name: Microsoft Teams messages were exported from conversation with suspicious characteristics
Severity: Low
