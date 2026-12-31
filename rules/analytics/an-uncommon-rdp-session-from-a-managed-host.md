# An uncommon RDP session from a managed host
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: XDR Agent
Tags: Enhanced RDP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-uncommon-rdp-session-from-a-managed-host

## Description

An RDP session was established with uncommon parameters from a managed host.

## Attacker's goals

Adversaries may use RDP for initial access or lateral movement within a network.

## Investigative actions

Investigate the source and destination of the RDP communication. Check if this communication is legitimate and expected. Analyze the user and process that initiated the RDP connection.

## Variations (fields that differ from the rule above)

### An uncommon RDP session initiated by a chained RDP client
Sev: Low

**Description:**
An RDP session was established by a process that is itself an RDP client, which is uncommon behavior.

### An uncommon RDP session initiated by a globally rare RDP client
Sev: Low

**Description:**
An RDP session was established by a process hash that has not been seen globally, which is uncommon.

### An uncommon RDP session initiated by a rare RDP client
Sev: Low

**Description:**
An RDP session was established by a process hash that is rare in the environment.

### An uncommon RDP session from a host that rarely initiates RDP
Sev: Low

**Description:**
An RDP session was initiated from a host that does not typically establish RDP connections.

### An uncommon RDP session initiated by a process with rare causality
Sev: Low

**Description:**
An RDP session was established by a process with an uncommon parent process relationship.
