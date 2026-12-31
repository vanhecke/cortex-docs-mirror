# Suspicious API call from a Tor exit node
Sev: High
Tactic: Command and Control (TA0011); Initial Access (TA0001)
Tech: Proxy: Multi-hop Proxy (T1090.003); Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API, OCI Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-api-call-from-a-tor-exit-node

## Description

A cloud API was called from a Tor exit node.

## Attacker's goals

Conceal information about malicious activities, such as location and network usage.

## Investigative actions

Block all web traffic to and from public Tor entry and exit nodes.

## Variations (fields that differ from the rule above)

### Suspicious Kubernetes API call from a Tor exit node

**Description:**
A Kubernetes API was called from a Tor exit node.

### A Failed API call from a Tor exit node
Sev: Informational
