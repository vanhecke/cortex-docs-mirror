# Suspicious API call from a Tor exit node

ID: analytics/suspicious-api-call-from-a-tor-exit-node
Severity: High
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003), Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Command and Control (TA0011), Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API, OCI Analytics

A cloud API was called from a Tor exit node.

## Goal

Conceal information about malicious activities, such as location and network usage.

## Response

Block all web traffic to and from public Tor entry and exit nodes.

## Variation 1: Suspicious Kubernetes API call from a Tor exit node

Name: Suspicious Kubernetes API call from a Tor exit node
Description: A Kubernetes API was called from a Tor exit node.

## Variation 2: A Failed API call from a Tor exit node

Name: A Failed API call from a Tor exit node
Severity: Informational
