# Globally uncommon injection from a signed process

ID: analytics/globally-uncommon-injection-from-a-signed-process
Severity: Informational
Type: analytics_bioc
MITRE: System Binary Proxy Execution (T1218), Process Injection (T1055), Compromise Host Software Binary (T1554)
Tactics: Stealth (TA0005), Persistence (TA0003)
Data sources: XDR Agent
Tags: Injection Analytics, Global Anomaly Analytics

A signed process injected into another process that it does not normally target at a global level.

## Goal

Attackers may use various methods to execute code in the context of a signed process to avoid detection.

## Response

Check if the actor process loaded a suspicious DLL before the alert. Check if the actor process was injected before the alert. Check if the process execution and connections are legitimate.

## Variation 1: Globally uncommon suspicious injection from a signed process

Name: Globally uncommon suspicious injection from a signed process
Severity: Medium
Description: A non-injected thread in a signed process with a suspicious injection type injected into another process that it does not normally target at a global level.

## Variation 2: Globally uncommon injection from a signed process which was executed by a scheduled task

Name: Globally uncommon injection from a signed process which was executed by a scheduled task
Severity: Low

## Variation 3: Globally uncommon injection from a signed process

Severity: Low
