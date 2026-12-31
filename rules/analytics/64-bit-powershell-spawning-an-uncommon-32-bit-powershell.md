# 64-bit PowerShell spawning an uncommon 32-bit PowerShell
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/64-bit-powershell-spawning-an-uncommon-32-bit-powershell

## Description

64-bit PowerShell spawning an uncommon 32-bit PowerShell.

## Attacker's goals

An attacker may spawn a 32-bit PowerShell to maximize compatibility across hosts while executing malicious code.

## Investigative actions

Determine whether the 32-bit PowerShell execution and its command line are expected for this host and user. Inspect the command line, script path, and parent process chain. Verify whether the initiating tool is a known/approved automation.
