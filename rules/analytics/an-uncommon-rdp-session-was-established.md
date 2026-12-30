# An uncommon RDP session was established

ID: analytics/an-uncommon-rdp-session-was-established
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: Enhanced RDP Analytics

An RDP session was established with uncommon parameters.

## Goal

Adversaries may use RDP for initial access or lateral movement within a network.

## Response

Investigate the source and destination of the RDP communication. Check if this communication is legitimate and expected. Analyze the user and process that initiated the RDP connection.

## Variation 1: An uncommon RDP session was established by an RMM actor

Name: An uncommon RDP session was established by an RMM actor
Severity: Low
Description: An RDP session was established with uncommon parameters. The session was initiated under a Remote Monitoring & Management CGO.

## Variation 2: An uncommon RDP session was established from a Suspicious Autonomous System (AS)

Name: An uncommon RDP session was established from a Suspicious Autonomous System (AS)
Severity: Medium

## Variation 3: An uncommon RDP session was established originating from a chained RDP session which is also from a rare subnet

Name: An uncommon RDP session was established originating from a chained RDP session which is also from a rare subnet
Severity: Low
Description: An RDP session was established with uncommon parameters. The connection appears to originate from an endpoint that itself received an RDP connection, suggesting a chained session.

## Variation 4: An uncommon RDP session was established between subnets with no prior communication

Name: An uncommon RDP session was established between subnets with no prior communication
Severity: Low
Description: An RDP session was established with uncommon parameters. The source and destination subnets have not been observed communicating with each other previously.

## Variation 5: An uncommon RDP session was established involving subnets with no prior RDP history

Name: An uncommon RDP session was established involving subnets with no prior RDP history
Severity: Low
Description: An RDP session was established with uncommon parameters. Neither the source nor the destination subnet has been observed participating in RDP sessions previously.

## Variation 6: An uncommon RDP session was established involving a destination subnet which rarely receives incoming RDP sessions

Name: An uncommon RDP session was established involving a destination subnet which rarely receives incoming RDP sessions
Severity: Low
Description: An RDP session was established with uncommon parameters. The destination subnet is rarely involved in RDP activity.
