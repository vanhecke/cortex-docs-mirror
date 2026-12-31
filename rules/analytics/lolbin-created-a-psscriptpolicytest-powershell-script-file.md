# LOLBIN created a PSScriptPolicyTest PowerShell script file
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/lolbin-created-a-psscriptpolicytest-powershell-script-file

## Description

A LOLBIN created a PSScriptPolicyTest file. This may be a sign of malicious PowerShell execution without directly invoking the powershell.exe binary.

## Attacker's goals

Executing PowerShell scripts in a stealthy manner.

## Investigative actions

Investigate the process and command line that created the file and whether it's benign or normal for this host. Investigate the created PowerShell file for potential malicious commands.

## Variations (fields that differ from the rule above)

### LOLBIN created a larger than usual PSScriptPolicyTest PowerShell script file
Sev: Medium
