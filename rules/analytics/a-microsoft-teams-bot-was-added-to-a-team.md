# A Microsoft Teams bot was added to a team

ID: analytics/a-microsoft-teams-bot-was-added-to-a-team
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Application Integration (T1671)
Tactics: Persistence (TA0003)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

A user added a bot to a team in Microsoft Teams.

## Goal

Attackers may leverage Teams bots to maintain persistent access to compromised Teams accounts.

## Response

Confirm that the bot was created by a certified and trusted entity. Evaluate the permissions requested by the bot to determine if they are excessive or unusual. Determine if it is within the user's role to add bots to teams. Follow further actions done by the account.

## Variation 1: A Microsoft Teams bot was added to a team with suspicious characteristics

Name: A Microsoft Teams bot was added to a team with suspicious characteristics
Severity: Low
