# A Microsoft Teams bot was added to a team
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Cloud Application Integration (T1671)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-microsoft-teams-bot-was-added-to-a-team

## Description

A user added a bot to a team in Microsoft Teams.

## Attacker's goals

Attackers may leverage Teams bots to maintain persistent access to compromised Teams accounts.

## Investigative actions

Confirm that the bot was created by a certified and trusted entity. Evaluate the permissions requested by the bot to determine if they are excessive or unusual. Determine if it is within the user's role to add bots to teams. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### A Microsoft Teams bot was added to a team with suspicious characteristics
Sev: Low
