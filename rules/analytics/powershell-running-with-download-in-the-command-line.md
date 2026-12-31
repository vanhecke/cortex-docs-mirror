# PowerShell running with download in the command line
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/powershell-running-with-download-in-the-command-line

## Description

PowerShell can be used to download malicious content from the internet.

## Attacker's goals

Download and execute malicious payloads using PowerShell.

## Investigative actions

Review the full command line to identify the download URL. Check the downloaded content and its purpose. Verify whether this is a legitimate administrative action.

## Variations (fields that differ from the rule above)

### PowerShell running with download in the command line from an untrusted actor
Sev: Low
