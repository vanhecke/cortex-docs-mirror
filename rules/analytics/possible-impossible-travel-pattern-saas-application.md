# Possible Impossible Travel Pattern - SaaS Application

ID: analytics/possible-impossible-travel-pattern-saas-application
Severity: Informational
Type: analytics
MITRE: Compromise Accounts (T1586), Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001), Resource Development (TA0042)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user logged in from several countries in a short period, including at least one location that is rare for the user or organization. This suspicious activity may be a sign of credential theft.

## Goal

An attacker who compromises user credentials will leverage those credentials to gain initial access to the corporate network. To obfuscate their true origin, adversaries commonly route traffic through proxies or VPNs across multiple geographic locations.

## Response

Review the source IPs and AS organizations. Check if they are associated with known corporate VPNs, cloud hosting providers, or personal VPN services. Examine recent activity associated with the user in the relevant SaaS application, focusing on suspicious actions such as MFA changes or unusual data access.

## Variation 1: Rare Country Login - Impossible Traveler (SaaS Application)

Name: Rare Country Login - Impossible Traveler (SaaS Application)
Severity: Low

## Variation 2: Possible Impossible Travel Pattern - SaaS Application with at least one IP tagged as a suspicious IP

Name: Possible Impossible Travel Pattern - SaaS Application with at least one IP tagged as a suspicious IP
Severity: Low
