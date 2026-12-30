# External user created a Microsoft Teams conversation with suspicious operations

ID: analytics/external-user-created-a-microsoft-teams-conversation-with-suspicious-operations
Severity: Informational
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

An external user created a Microsoft Teams conversation with users in the organization with additional suspicious operations.

## Goal

Attackers may leverage Microsoft Teams to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Response

Confirm that the tenant and user are authorized to start a conversation with users in the organization. Verify whether any user was removed from the conversation, and determine the reason for their removal. Verify the content of the conversation and validate that there is no phishing attempt being made. Inspect links and URLs that might have been sent in the conversation. Check external domain reputation. Review past communication from the external user. Follow further actions done by the account.

## Variation 1: An external user initiated a Microsoft Teams chat in which a suspicious link was shared and a member was removed

Name: An external user initiated a Microsoft Teams chat in which a suspicious link was shared and a member was removed
Severity: Low
Description: An external user initiated a Microsoft Teams chat in which a link, with a domain that hasn't been seen the last 30 days, was shared, and a member was removed.

## Variation 2: An external user created a chat and shortly after sent a link with a newly seen domain name

Name: An external user created a chat and shortly after sent a link with a newly seen domain name
Severity: Low
Description: An external user created a chat and shortly after sent a link to a conversation via Microsoft Teams that refers to a domain that was seen for the first time in the past 30 days.

## Variation 3: An external user initiated a Microsoft Teams chat in which a link was shared and a member was removed

Name: An external user initiated a Microsoft Teams chat in which a link was shared and a member was removed
Severity: Low
Description: An external user initiated a Microsoft Teams chat in which a link with a rarely seen domain was shared, and a member was removed.

## Variation 4: An external user created a chat then sent a link with a file for the first time via Microsoft Teams

Name: An external user created a chat then sent a link with a file for the first time via Microsoft Teams
Severity: Low
Description: An external user sent a link for the first time during the past 30 days in a Microsoft Teams conversation, and the link points to a file.

## Variation 5: An external user created a chat with a suspicious user or chat name and then sent a link via Microsoft Teams

Name: An external user created a chat with a suspicious user or chat name and then sent a link via Microsoft Teams
Severity: Low
Description: An external user created a chat with a suspicious user or chat name and sent a link in Microsoft Teams, which can be a phishing attempt.

## Variation 6: External user created a Microsoft Teams conversation with a suspicious user or chat name and shortly after removed a user from it

Name: External user created a Microsoft Teams conversation with a suspicious user or chat name and shortly after removed a user from it
Severity: Low
Description: An external user created a conversation with a suspicious user or chat name, and then removed a member, which could indicate potential suspicious activity.

## Variation 7: External user created a Microsoft Teams conversation with suspicious operations with suspicious characteristics

Name: External user created a Microsoft Teams conversation with suspicious operations with suspicious characteristics
Severity: Low

## Variation 8: An external user created a chat then sent a link via Microsoft Teams

Name: An external user created a chat then sent a link via Microsoft Teams
Description: An external user created a chat and sent a link in Microsoft Teams, which can be a phishing attempt.

## Variation 9: An external user created a chat and then sent a link via Microsoft Teams

Name: An external user created a chat and then sent a link via Microsoft Teams
Description: An external user created a chat and sent a link in Microsoft Teams, which can be a phishing attempt.

## Variation 10: External user created a Microsoft Teams conversation and shortly after removed a user from it

Name: External user created a Microsoft Teams conversation and shortly after removed a user from it
Description: An external user created a conversation and then removed a member, which could indicate potential suspicious activity.
