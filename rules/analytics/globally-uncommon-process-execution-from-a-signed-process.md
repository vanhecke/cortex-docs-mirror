# Globally uncommon process execution from a signed process
Sev: Informational
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: XDR Agent
Tags: Global Anomaly Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/globally-uncommon-process-execution-from-a-signed-process

## Description

A signed process has executed a process that, on a global level, it usually doesn't execute.

## Attacker's goals

Unusual processes may be executed for various purposes, including exfiltration, lateral movement, etc.

## Investigative actions

Check if the actor process was injected or loaded a suspicious DLL before the alert. Check if the process execution and connections are legitimate.

## Variations (fields that differ from the rule above)

### Globally uncommon process execution from a signed process from a known vendor
Sev: Medium

### Globally rare process execution from a signed process
Sev: Medium

### Globally uncommon process execution from an injected thread in a signed process
Sev: Low
Tactic: Execution (TA0002); Stealth (TA0005)
Tech: User Execution (T1204); Process Injection (T1055)

**Description:**
An injected thread in a signed process has executed a process that, on a global level, it usually doesn't execute.

### Globally uncommon process execution from a web server process or CGO
Sev: Low
Tactic: Execution (TA0002); Initial Access (TA0001); Persistence (TA0003)
Tech: User Execution (T1204); External Remote Services (T1133); Server Software Component: Web Shell (T1505.003)

**Description:**
A web server process or CGO has executed a process that, on a global level, it usually doesn't execute.
