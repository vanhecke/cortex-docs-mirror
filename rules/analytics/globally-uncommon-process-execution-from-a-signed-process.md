# Globally uncommon process execution from a signed process

ID: analytics/globally-uncommon-process-execution-from-a-signed-process
Severity: Informational
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Global Anomaly Analytics

A signed process has executed a process that, on a global level, it usually doesn't execute.

## Goal

Unusual processes may be executed for various purposes, including exfiltration, lateral movement, etc.

## Response

Check if the actor process was injected or loaded a suspicious DLL before the alert. Check if the process execution and connections are legitimate.

## Variation 1: Globally uncommon process execution from a signed process from a known vendor

Name: Globally uncommon process execution from a signed process from a known vendor
Severity: Medium

## Variation 2: Globally rare process execution from a signed process

Name: Globally rare process execution from a signed process
Severity: Medium

## Variation 3: Globally uncommon process execution from an injected thread in a signed process

Name: Globally uncommon process execution from an injected thread in a signed process
Severity: Low
Description: An injected thread in a signed process has executed a process that, on a global level, it usually doesn't execute.
MITRE: User Execution (T1204), Process Injection (T1055)
Tactics: Execution (TA0002), Stealth (TA0005)

## Variation 4: Globally uncommon process execution from a web server process or CGO

Name: Globally uncommon process execution from a web server process or CGO
Severity: Low
Description: A web server process or CGO has executed a process that, on a global level, it usually doesn't execute.
MITRE: User Execution (T1204), External Remote Services (T1133), Server Software Component: Web Shell (T1505.003)
Tactics: Execution (TA0002), Initial Access (TA0001), Persistence (TA0003)
