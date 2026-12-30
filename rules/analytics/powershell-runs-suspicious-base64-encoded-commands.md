# PowerShell runs suspicious base64-encoded commands

ID: analytics/powershell-runs-suspicious-base64-encoded-commands
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: XDR Agent

Running PowerShell with a base64-encoded payload in the command line is often used by attackers to evade detection.

## Goal

Run code to perform actions or download other malicious programs.

## Response

Check if the initiator process is malicious. Check for other operations by the PowerShell instance.

## Variation 1: PowerShell runs rare base64-encoded command via remote causality actor

Name: PowerShell runs rare base64-encoded command via remote causality actor
Severity: Medium

## Variation 2: PowerShell runs rare base64-encoded command by windows built-in scripting engine

Name: PowerShell runs rare base64-encoded command by windows built-in scripting engine
Severity: High

## Variation 3: PowerShell runs suspicious base64-encoded commands by an AI agent

Name: PowerShell runs suspicious base64-encoded commands by an AI agent
