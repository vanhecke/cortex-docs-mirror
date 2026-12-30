# ClickFix - PowerShell executed through the run application

ID: analytics/clickfix-powershell-executed-through-the-run-application
Severity: Low
Type: analytics_bioc
MITRE: User Execution (T1204), Phishing (T1566)
Tactics: Execution (TA0002), Initial Access (TA0001)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An attacker may be trying to trick a user to execute PowerShell through the run application.

## Goal

An attacker may be trying to trick a user to execute PowerShell through the run application.

## Response

Check if the command line is known in the organization or malicious. And ask the user what is the source of it.

## Variation 1: ClickFix - PowerShell command executed through the run application and using Invoke-Expression cmdlet

Name: ClickFix - PowerShell command executed through the run application and using Invoke-Expression cmdlet
Severity: High

## Variation 2: ClickFix - Long PowerShell command executed through the run application with URL in the command

Name: ClickFix - Long PowerShell command executed through the run application with URL in the command
Severity: High

## Variation 3: ClickFix - Long encoded PowerShell command executed through the run application

Name: ClickFix - Long encoded PowerShell command executed through the run application
Severity: High

## Variation 4: ClickFix - Schedule task PowerShell command executed through the run application

Name: ClickFix - Schedule task PowerShell command executed through the run application
Severity: High
