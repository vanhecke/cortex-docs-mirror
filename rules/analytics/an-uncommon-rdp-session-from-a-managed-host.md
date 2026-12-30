# An uncommon RDP session from a managed host

ID: analytics/an-uncommon-rdp-session-from-a-managed-host
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: Enhanced RDP Analytics

An RDP session was established with uncommon parameters from a managed host.

## Goal

Adversaries may use RDP for initial access or lateral movement within a network.

## Response

Investigate the source and destination of the RDP communication. Check if this communication is legitimate and expected. Analyze the user and process that initiated the RDP connection.

## Variation 1: An uncommon RDP session initiated by a chained RDP client

Name: An uncommon RDP session initiated by a chained RDP client
Severity: Low
Description: An RDP session was established by a process that is itself an RDP client, which is uncommon behavior.

## Variation 2: An uncommon RDP session initiated by a globally rare RDP client

Name: An uncommon RDP session initiated by a globally rare RDP client
Severity: Low
Description: An RDP session was established by a process hash that has not been seen globally, which is uncommon.

## Variation 3: An uncommon RDP session initiated by a rare RDP client

Name: An uncommon RDP session initiated by a rare RDP client
Severity: Low
Description: An RDP session was established by a process hash that is rare in the environment.

## Variation 4: An uncommon RDP session from a host that rarely initiates RDP

Name: An uncommon RDP session from a host that rarely initiates RDP
Severity: Low
Description: An RDP session was initiated from a host that does not typically establish RDP connections.

## Variation 5: An uncommon RDP session initiated by a process with rare causality

Name: An uncommon RDP session initiated by a process with rare causality
Severity: Low
Description: An RDP session was established by a process with an uncommon parent process relationship.
