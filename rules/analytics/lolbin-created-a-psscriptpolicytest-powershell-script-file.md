# LOLBIN created a PSScriptPolicyTest PowerShell script file

ID: analytics/lolbin-created-a-psscriptpolicytest-powershell-script-file
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LOLBIN Execution Analytics

A LOLBIN created a PSScriptPolicyTest file. This may be a sign of malicious PowerShell execution without directly invoking the powershell.exe binary.

## Goal

Executing PowerShell scripts in a stealthy manner.

## Response

Investigate the process and command line that created the file and whether it's benign or normal for this host. Investigate the created PowerShell file for potential malicious commands.

## Variation 1: LOLBIN created a larger than usual PSScriptPolicyTest PowerShell script file

Name: LOLBIN created a larger than usual PSScriptPolicyTest PowerShell script file
Severity: Medium
