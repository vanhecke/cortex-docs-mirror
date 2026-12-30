# Possible external phishing attack via Microsoft Teams

ID: analytics/possible-external-phishing-attack-via-microsoft-teams
Severity: Low
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Azure Audit Log, AzureAD, AzureAD Audit Log, Microsoft Graph Logs, Office 365 Audit, Okta, Okta Audit Log, Palo Alto Networks Firewall EAL Logs, Palo Alto Networks Firewall threat Logs, Palo Alto Networks Global Protect, Third-Party VPNs, Slack Audit Log, XDR Agent, XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module
Tags: Microsoft Teams

An external tenant is possibly attempting a phishing attack via Microsoft Teams.

## Goal

Attackers may leverage Microsoft Teams to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Response

Verify the suspicious sign-in activity to validate the legitimacy of the suspicious login. Review Teams chat logs and meeting invites for interactions with external tenants, focusing on unusual file sharing or unsolicited links. Hunt for known phishing indicators (suspicious domains, URL patterns, or IPs) in the Teams messages and linked content. Evaluate the external tenant reputation. Check for anomalous MS Teams actions like suspicious application installation, message extraction, policy changes or internal spear phishing attempts linked to the user post-login. Follow further actions done by the account.

## Variation 1: Potential phishing attack with post compromise stages had been detected

Name: Potential phishing attack with post compromise stages had been detected
Severity: High
Description: Suspicious Microsoft Teams phishing activity detected across multiple indicators, the activities have strong indications of a malicious login and post compromise actions.

## Variation 2: Potential phishing attack via Microsoft Teams has been detected

Name: Potential phishing attack via Microsoft Teams has been detected
Severity: Medium
Description: Suspicious Microsoft Teams phishing activity detected across multiple indicators, the activities have strong indications of a malicious login.

## Variation 3: Potential phishing attack with post compromise activities in Microsoft Teams has been detected

Name: Potential phishing attack with post compromise activities in Microsoft Teams has been detected
Severity: Medium
Description: Suspicious Microsoft Teams phishing activity detected across multiple indicators.
