# Possible multistage attack in Microsoft Teams

ID: analytics/possible-multistage-attack-in-microsoft-teams
Severity: Low
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Office 365 Audit
Modules: Identity Threat Module
Tags: Microsoft Teams

Possible multistage attack in Microsoft Teams.

## Goal

Attackers may leverage Microsoft Teams to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Response

Verify the suspicious activity to validate the legitimacy of the user's actions. Review Teams chat logs and meeting invites for interactions with external tenants, focusing on unusual file sharing or unsolicited links. Hunt for known phishing indicators (suspicious domains, URL patterns, or IPs) in the Teams messages and linked content. Evaluate the external tenant reputation. Check for anomalous MS Teams actions like suspicious application installation, message extraction, policy changes or internal spear phishing attempts linked to the user post-login. Follow further actions done by the account.

## Variation 1: Malicious activity had been detected with strong indicators

Name: Malicious activity had been detected with strong indicators
Severity: Medium
Description: Malicious Microsoft Teams activity detected across multiple indicators, the activities have strong indications of a malicious action.
