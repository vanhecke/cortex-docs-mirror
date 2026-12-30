# Ping to localhost from an uncommon, unsigned parent process

ID: analytics/ping-to-localhost-from-an-uncommon-unsigned-parent-process
Severity: Informational
Type: analytics_bioc
MITRE: Virtualization/Sandbox Evasion (T1497)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Ping is often used by malware and attackers to delay the execution of suspicious commands in sandbox environments.

## Goal

Use ping as an easy way to wait to try and evade detection between executions.

## Response

Validate if the executing process is malicious.
