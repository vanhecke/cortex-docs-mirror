# 64-bit PowerShell spawning an uncommon 32-bit PowerShell

ID: analytics/64-bit-powershell-spawning-an-uncommon-32-bit-powershell
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: XDR Agent

64-bit PowerShell spawning an uncommon 32-bit PowerShell.

## Goal

An attacker may spawn a 32-bit PowerShell to maximize compatibility across hosts while executing malicious code.

## Response

Determine whether the 32-bit PowerShell execution and its command line are expected for this host and user. Inspect the command line, script path, and parent process chain. Verify whether the initiating tool is a known/approved automation.
