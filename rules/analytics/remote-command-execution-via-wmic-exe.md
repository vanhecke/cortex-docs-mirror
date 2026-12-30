# Remote command execution via wmic.exe

ID: analytics/remote-command-execution-via-wmic-exe
Severity: Low
Type: analytics_bioc
MITRE: Windows Management Instrumentation (T1047)
Tactics: Execution (TA0002)
Data sources: XDR Agent

Remote command execution using the Windows Management Instrumentation command-line tool.

## Goal

The attacker is expanding his reach into your network by executing commands on a remote endpoint.

## Response

Examine Alert Details > Overview to identify the source endpoint, process running the command execution, process owner, and execution destination.

## Variation 1: Remote command execution via wmic.exe by an AI agent

Name: Remote command execution via wmic.exe by an AI agent
Severity: Medium

## Variation 2: Remote command execution via wmic.exe

Severity: Medium
