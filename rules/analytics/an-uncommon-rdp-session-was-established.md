# An uncommon RDP session was established
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: XDR Agent
Tags: Enhanced RDP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-uncommon-rdp-session-was-established

## Description

An RDP session was established with uncommon parameters.

## Attacker's goals

Adversaries may use RDP for initial access or lateral movement within a network.

## Investigative actions

Investigate the source and destination of the RDP communication. Check if this communication is legitimate and expected. Analyze the user and process that initiated the RDP connection.

## Variations (fields that differ from the rule above)

### An uncommon RDP session was established by an RMM actor
Sev: Low

**Description:**
An RDP session was established with uncommon parameters. The session was initiated under a Remote Monitoring & Management CGO.

### An uncommon RDP session was established from a Suspicious Autonomous System (AS)
Sev: Medium

### An uncommon RDP session was established originating from a chained RDP session which is also from a rare subnet
Sev: Low

**Description:**
An RDP session was established with uncommon parameters. The connection appears to originate from an endpoint that itself received an RDP connection, suggesting a chained session.

### An uncommon RDP session was established between subnets with no prior communication
Sev: Low

**Description:**
An RDP session was established with uncommon parameters. The source and destination subnets have not been observed communicating with each other previously.

### An uncommon RDP session was established involving subnets with no prior RDP history
Sev: Low

**Description:**
An RDP session was established with uncommon parameters. Neither the source nor the destination subnet has been observed participating in RDP sessions previously.

### An uncommon RDP session was established involving a destination subnet which rarely receives incoming RDP sessions
Sev: Low

**Description:**
An RDP session was established with uncommon parameters. The destination subnet is rarely involved in RDP activity.
