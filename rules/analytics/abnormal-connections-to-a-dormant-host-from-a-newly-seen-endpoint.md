# Abnormal connections to a dormant host from a newly seen endpoint

ID: analytics/abnormal-connections-to-a-dormant-host-from-a-newly-seen-endpoint
Severity: Informational
Type: analytics
MITRE: Remote System Discovery (T1018)
Tactics: Discovery (TA0007)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

The endpoint has performed multiple connections to an endpoint that is relatively inactive on the network.

## Goal

While probing the network, an attacker may discover dormant hosts. These inactive systems can then be used for lateral movement or privilege escalation.

## Response

Validate that the source is not a sanctioned port scanner. Check for suspicious artifacts in the endpoint profile.

## Variation 1: Abnormal connections to a dormant host

Name: Abnormal connections to a dormant host
Severity: Low
