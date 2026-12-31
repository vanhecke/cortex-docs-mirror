# User installed an application in Microsoft Teams via Graph API
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Cloud Application Integration (T1671)
ReqData: Microsoft Graph Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-installed-an-application-in-microsoft-teams-via-graph-api

## Description

A user who rarely uses the Graph API to install Microsoft Teams applications has installed one using it.

## Attacker's goals

Attackers may leverage Teams applications to maintain persistent access to compromised Teams accounts.

## Investigative actions

Verify the user's role and typical usage of Microsoft Graph API. Check if the user's account has recently logged in from unusual locations or devices. Review recent email and chat activity to identify any phishing or suspicious messages sent. Examine the Graph API call logs to see what actions were performed and their timestamps. Correlate with endpoint logs to detect any malware or suspicious processes running on the user's device. Check for signs of account compromise, such as password changes or MFA bypass attempts. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### User installed an application in Microsoft Teams via Graph API from a first seen ASN
Sev: Low
