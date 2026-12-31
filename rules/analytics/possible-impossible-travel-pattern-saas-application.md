# Possible Impossible Travel Pattern - SaaS Application
Sev: Informational
Tactic: Initial Access (TA0001); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-impossible-travel-pattern-saas-application

## Description

A user logged in from several countries in a short period, including at least one location that is rare for the user or organization. This suspicious activity may be a sign of credential theft.

## Attacker's goals

An attacker who compromises user credentials will leverage those credentials to gain initial access to the corporate network. To obfuscate their true origin, adversaries commonly route traffic through proxies or VPNs across multiple geographic locations.

## Investigative actions

Review the source IPs and AS organizations. Check if they are associated with known corporate VPNs, cloud hosting providers, or personal VPN services. Examine recent activity associated with the user in the relevant SaaS application, focusing on suspicious actions such as MFA changes or unusual data access.

## Variations (fields that differ from the rule above)

### Rare Country Login - Impossible Traveler (SaaS Application)
Sev: Low

### Possible Impossible Travel Pattern - SaaS Application with at least one IP tagged as a suspicious IP
Sev: Low
