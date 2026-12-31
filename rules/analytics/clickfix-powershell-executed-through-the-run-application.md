# ClickFix - PowerShell executed through the run application
Sev: Low
Tactic: Execution (TA0002); Initial Access (TA0001)
Tech: User Execution (T1204); Phishing (T1566)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/clickfix-powershell-executed-through-the-run-application

## Description

An attacker may be trying to trick a user to execute PowerShell through the run application.

## Attacker's goals

An attacker may be trying to trick a user to execute PowerShell through the run application.

## Investigative actions

Check if the command line is known in the organization or malicious. And ask the user what is the source of it.

## Variations (fields that differ from the rule above)

### ClickFix - PowerShell command executed through the run application and using Invoke-Expression cmdlet
Sev: High

### ClickFix - Long PowerShell command executed through the run application with URL in the command
Sev: High

### ClickFix - Long encoded PowerShell command executed through the run application
Sev: High

### ClickFix - Schedule task PowerShell command executed through the run application
Sev: High
