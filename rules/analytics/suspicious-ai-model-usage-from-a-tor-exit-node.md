# Suspicious AI model usage from a Tor exit node

ID: analytics/suspicious-ai-model-usage-from-a-tor-exit-node
Severity: High
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003)
Tactics: Command and Control (TA0011)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity invoked an AI model from a Tor exit node.

## Goal

Conceal information about malicious activities, such as location and network usage.

## Response

Block all web traffic to and from public Tor entry and exit nodes.

## Variation 1: Failed AI model usage from a Tor exit node

Name: Failed AI model usage from a Tor exit node
Severity: Informational
