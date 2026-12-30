# User installed an application in Microsoft Teams via Graph API

ID: analytics/user-installed-an-application-in-microsoft-teams-via-graph-api
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Application Integration (T1671)
Tactics: Persistence (TA0003)
Data sources: Microsoft Graph Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

A user who rarely uses the Graph API to install Microsoft Teams applications has installed one using it.

## Goal

Attackers may leverage Teams applications to maintain persistent access to compromised Teams accounts.

## Response

Verify the user's role and typical usage of Microsoft Graph API. Check if the user's account has recently logged in from unusual locations or devices. Review recent email and chat activity to identify any phishing or suspicious messages sent. Examine the Graph API call logs to see what actions were performed and their timestamps. Correlate with endpoint logs to detect any malware or suspicious processes running on the user's device. Check for signs of account compromise, such as password changes or MFA bypass attempts. Follow further actions done by the account.

## Variation 1: User installed an application in Microsoft Teams via Graph API from a first seen ASN

Name: User installed an application in Microsoft Teams via Graph API from a first seen ASN
Severity: Low
