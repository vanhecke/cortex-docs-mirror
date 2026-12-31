# A successful SaaS sign-in from TOR
Sev: High
Tactic: Initial Access (TA0001); Command and Control (TA0011)
Tech: Proxy: Multi-hop Proxy (T1090.003); Valid Accounts (T1078)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/a-successful-saas-sign-in-from-tor

## Description

A successful sign-in from a TOR exit node.

## Attacker's goals

Gain initial access to organization and hiding itself.

## Investigative actions

Block all web traffic to and from public Tor entry and exit nodes. Search for additional logins from the same user around the alert timestamp.

## Variations (fields that differ from the rule above)

### A successful SaaS sign-in from TOR via Mobile Device
Sev: Medium
