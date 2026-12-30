# Suspicious process loads a known PowerShell module

ID: analytics/suspicious-process-loads-a-known-powershell-module
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: XDR Agent

A non-PowerShell process loaded a known PowerShell module. This image load may be an indication of PowerShell execution without directly invoking the PowerShell.exe binary.

## Goal

An attacker is attempting to run PowerShell without PowerShell.exe to evade detection.

## Response

Investigate the process and command line executed and whether it's benign or normal for this host.

## Variation 1: Suspicious unsigned process loads a known PowerShell module

Name: Suspicious unsigned process loads a known PowerShell module
Severity: Low

## Variation 2: Office process loads a known PowerShell DLL

Name: Office process loads a known PowerShell DLL
Severity: High
Description: A Microsoft Office process loaded a known PowerShell module. This image load may be a sign of PowerShell execution without directly invoking the PowerShell.exe binary.
