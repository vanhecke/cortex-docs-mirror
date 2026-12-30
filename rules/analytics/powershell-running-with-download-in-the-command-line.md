# PowerShell running with download in the command line

ID: analytics/powershell-running-with-download-in-the-command-line
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: XDR Agent

PowerShell can be used to download malicious content from the internet.

## Goal

Download and execute malicious payloads using PowerShell.

## Response

Review the full command line to identify the download URL. Check the downloaded content and its purpose. Verify whether this is a legitimate administrative action.

## Variation 1: PowerShell running with download in the command line from an untrusted actor

Name: PowerShell running with download in the command line from an untrusted actor
Severity: Low
