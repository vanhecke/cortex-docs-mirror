# User sent messages in Microsoft Teams to multiple conversations via Graph API

ID: analytics/user-sent-messages-in-microsoft-teams-to-multiple-conversations-via-graph-api
Severity: Informational
Type: analytics
MITRE: Internal Spearphishing (T1534)
Tactics: Lateral Movement (TA0008)
Data sources: Microsoft Graph Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

A user who rarely uses the Graph API for Microsoft Teams messaging sent multiple messages using it.

## Goal

Attackers may leverage a compromised user account to send phishing or malicious messages via Graph API to multiple recipients, aiming to propagate the attack while evading detection.

## Response

Verify the user's role and typical usage of Microsoft Graph API. Check if the user's account has recently logged in from unusual locations or devices. Review recent email and chat activity to identify any phishing or suspicious messages sent. Examine the Graph API call logs to see what actions were performed and their timestamps. Correlate with endpoint logs to detect any malware or suspicious processes running on the user's device. Check for signs of account compromise, such as password changes or MFA bypass attempts. Follow further actions done by the account.

## Variation 1: User sent messages in Microsoft Teams to several conversations via Graph API with suspicious characteristics

Name: User sent messages in Microsoft Teams to several conversations via Graph API with suspicious characteristics
Severity: Low
