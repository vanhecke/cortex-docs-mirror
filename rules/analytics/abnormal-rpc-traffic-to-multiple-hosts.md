# Abnormal RPC traffic to multiple hosts

ID: analytics/abnormal-rpc-traffic-to-multiple-hosts
Severity: Low
Type: analytics
MITRE: Active Scanning (T1595), Active Scanning: Vulnerability Scanning (T1595.002)
Tactics: Reconnaissance (TA0043)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent with eXtended Threat Hunting (XTH)

The endpoint performed unfamiliar RPC activity to multiple hosts.

## Goal

An adversary may enumerate different protocols to gain information and plan its lateral movement over the network.

## Response

Check if the host is a newly deployed server that provides RPC based services to multiple hosts. Verify the legitimacy of the actor process (and its causality) that initiated this RPC traffic.

## Variation 1: Abnormal RPC traffic to multiple IPs

Name: Abnormal RPC traffic to multiple IPs
Severity: Informational
