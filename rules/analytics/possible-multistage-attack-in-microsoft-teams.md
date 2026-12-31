# Possible multistage attack in Microsoft Teams
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Office 365 Audit
DetMods: Identity Threat Module
Tags: Microsoft Teams
ActP: 14 Days
TestP: 12 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-multistage-attack-in-microsoft-teams

## Description

Possible multistage attack in Microsoft Teams.

## Attacker's goals

Attackers may leverage Microsoft Teams to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Investigative actions

Verify the suspicious activity to validate the legitimacy of the user's actions. Review Teams chat logs and meeting invites for interactions with external tenants, focusing on unusual file sharing or unsolicited links. Hunt for known phishing indicators (suspicious domains, URL patterns, or IPs) in the Teams messages and linked content. Evaluate the external tenant reputation. Check for anomalous MS Teams actions like suspicious application installation, message extraction, policy changes or internal spear phishing attempts linked to the user post-login. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### Malicious activity had been detected with strong indicators
Sev: Medium

**Description:**
Malicious Microsoft Teams activity detected across multiple indicators, the activities have strong indications of a malicious action.
