# Suspicious SaaS API call from a Tor exit node
Sev: High
Tactic: Command and Control (TA0011)
Tech: Proxy: Multi-hop Proxy (T1090.003)
ReqData: Box Audit Log; DropBox; Google Workspace Audit Logs; Office 365 Audit; Okta Audit Log; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-saas-api-call-from-a-tor-exit-node

## Description

A SaaS API was called from a Tor exit node.

## Attacker's goals

Conceal information about malicious activities, such as location and network usage.

## Investigative actions

Block all web traffic to and from public Tor entry and exit nodes.

## Variations (fields that differ from the rule above)

### A Failed API call from a Tor exit node
Sev: Informational

### Suspicious SaaS API call from a Tor exit node via Mobile Device
Sev: Medium
