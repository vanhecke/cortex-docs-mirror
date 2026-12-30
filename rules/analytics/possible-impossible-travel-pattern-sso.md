# Possible Impossible Travel Pattern - SSO

ID: analytics/possible-impossible-travel-pattern-sso
Severity: Informational
Type: analytics
MITRE: Compromise Accounts (T1586), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Resource Development (TA0042)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A user logged in from several countries in a short period, including at least one location that is rare for the user or organization. This suspicious activity may be a sign of credential theft.

## Goal

An attacker who compromises user credentials will leverage those credentials to gain initial access to the corporate network. To obfuscate their true origin, adversaries commonly route traffic through proxies or VPNs across multiple geographic locations.

## Response

Review the source IPs and AS organizations. Check if they are associated with known corporate VPNs, cloud hosting providers, or personal VPN services. Examine recent activity associated with the user in the relevant SSO provider, focusing on suspicious actions such as MFA changes or unusual data access.

## Variation 1: Azure First-Seen Device - Impossible Traveler

Name: Azure First-Seen Device - Impossible Traveler
Severity: Low

## Variation 2: Possible Impossible Travel Pattern - SSO via a suspicious IP

Name: Possible Impossible Travel Pattern - SSO via a suspicious IP
Severity: Low

## Variation 3: Rare Country Login - Impossible Traveler (SSO)

Name: Rare Country Login - Impossible Traveler (SSO)
Severity: Low
