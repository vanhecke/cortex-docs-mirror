# Rare AppID usage to a rare destination

ID: analytics/rare-appid-usage-to-a-rare-destination
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071), Non-Standard Port (T1571)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls

Rare AppID with port usage to rare destination.

## Goal

Attackers might use well-known ports with uncommon applications to avoid being detected by a non-application aware firewall or to bypass firewall rules based only on ports.

## Response

Investigate the endpoints participating in the session.

## Variation 1: Rare AppID usage to a rare destination using an unsigned process

Name: Rare AppID usage to a rare destination using an unsigned process
Severity: Low

## Variation 2: Rare AppID usage to a rare destination from an internet-facing server

Name: Rare AppID usage to a rare destination from an internet-facing server
Severity: Low
