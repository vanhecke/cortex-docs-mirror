# User exported multiple messages in Microsoft Teams via Graph API

ID: analytics/user-exported-multiple-messages-in-microsoft-teams-via-graph-api
Severity: Informational
Type: analytics
MITRE: Data from Information Repositories: Messaging Applications (T1213.005)
Tactics: Collection (TA0009)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

A user exported multiple messages in Microsoft Teams via Graph API.

## Goal

Attackers may leverage messages extraction from Microsoft Teams to collect sensitive data.

## Response

Confirm that the exported messages were extracted from a certified and trusted entity. Determine if it is within the user's role to extract messages from Microsoft Teams. Follow further actions done by the account and validate that the exported conversations were not sent to an untrusted entity.

## Variation 1: User exported multiple chats in Microsoft Teams via Graph API

Name: User exported multiple chats in Microsoft Teams via Graph API
Severity: Low

## Variation 2: User exported multiple messages in Microsoft Teams via Graph API by a privileged user for the first time

Name: User exported multiple messages in Microsoft Teams via Graph API by a privileged user for the first time
Severity: Low

## Variation 3: User exported multiple messages in Microsoft Teams via Graph API from a first seen ASN

Name: User exported multiple messages in Microsoft Teams via Graph API from a first seen ASN
Severity: Low

## Variation 4: User exported multiple messages in Microsoft Teams via Graph API with suspicious characteristics

Name: User exported multiple messages in Microsoft Teams via Graph API with suspicious characteristics
Severity: Low
