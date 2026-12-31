# Ping to localhost from an uncommon, unsigned parent process
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Virtualization/Sandbox Evasion (T1497)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/ping-to-localhost-from-an-uncommon-unsigned-parent-process

## Description

Ping is often used by malware and attackers to delay the execution of suspicious commands in sandbox environments.

## Attacker's goals

Use ping as an easy way to wait to try and evade detection between executions.

## Investigative actions

Validate if the executing process is malicious.
