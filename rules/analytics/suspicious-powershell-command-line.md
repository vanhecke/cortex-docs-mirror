# Suspicious PowerShell Command Line

ID: analytics/suspicious-powershell-command-line
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: XDR Agent

Attackers often leverage PowerShell one-liners, in which PowerShell is executed with suspicious options on the command line.

## Goal

Gain code execution on the host.

## Response

Check whether the command line executed is benign or normal for the host and/or user performing it. For example, the command line may be an administrative script.

## Variation 1: Suspicious PowerShell Command Line by an AI agent

Name: Suspicious PowerShell Command Line by an AI agent
