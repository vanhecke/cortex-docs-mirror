# Suspicious AI model usage from a Tor exit node
Sev: High
Tactic: Command and Control (TA0011)
Tech: Proxy: Multi-hop Proxy (T1090.003)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-ai-model-usage-from-a-tor-exit-node

## Description

A cloud identity invoked an AI model from a Tor exit node.

## Attacker's goals

Conceal information about malicious activities, such as location and network usage.

## Investigative actions

Block all web traffic to and from public Tor entry and exit nodes.

## Variations (fields that differ from the rule above)

### Failed AI model usage from a Tor exit node
Sev: Informational
