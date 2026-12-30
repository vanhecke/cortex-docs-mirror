# Suspicious SaaS API call from a Tor exit node

ID: analytics/suspicious-saas-api-call-from-a-tor-exit-node
Severity: High
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003)
Tactics: Command and Control (TA0011)
Data sources: Box Audit Log, DropBox, Google Workspace Audit Logs, Office 365 Audit, Okta Audit Log, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A SaaS API was called from a Tor exit node.

## Goal

Conceal information about malicious activities, such as location and network usage.

## Response

Block all web traffic to and from public Tor entry and exit nodes.

## Variation 1: A Failed API call from a Tor exit node

Name: A Failed API call from a Tor exit node
Severity: Informational

## Variation 2: Suspicious SaaS API call from a Tor exit node via Mobile Device

Name: Suspicious SaaS API call from a Tor exit node via Mobile Device
Severity: Medium
