# Suspicious process loads a known PowerShell module
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 8 Hours
src: analytics-alerts/alerts-by-name/suspicious-process-loads-a-known-powershell-module

## Description

A non-PowerShell process loaded a known PowerShell module. This image load may be an indication of PowerShell execution without directly invoking the PowerShell.exe binary.

## Attacker's goals

An attacker is attempting to run PowerShell without PowerShell.exe to evade detection.

## Investigative actions

Investigate the process and command line executed and whether it's benign or normal for this host.

## Variations (fields that differ from the rule above)

### Suspicious unsigned process loads a known PowerShell module
Sev: Low

### Office process loads a known PowerShell DLL
Sev: High

**Description:**
A Microsoft Office process loaded a known PowerShell module. This image load may be a sign of PowerShell execution without directly invoking the PowerShell.exe binary.
