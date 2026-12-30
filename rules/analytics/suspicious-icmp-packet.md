# Suspicious ICMP packet

ID: analytics/suspicious-icmp-packet
Severity: Low
Type: analytics_bioc
MITRE: Protocol Tunneling (T1572)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

An ICMP router advertisement was sent by a host.

## Goal

Make the victim change his routing table.

## Response

Investigate why the source host sent an ICMP router advertisement and if it changed the destination target routing table.

## Variation 1: Suspicious ICMP packet that resemble an ICMP redirect attack

Name: Suspicious ICMP packet that resemble an ICMP redirect attack
Severity: Informational
Description: ICMP redirect was sent by a user.
