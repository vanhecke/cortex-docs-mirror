# PowerShell script executed from a temporary directory
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data Staged: Local Data Staging (T1074.001)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/powershell-script-executed-from-a-temporary-directory

## Description

An attacker may try to avoid detection by executing a PowerShell script from a temporary directory.

## Attacker's goals

Execute malicious PowerShell scripts from a temporary directory to avoid detection.

## Investigative actions

Review the full PowerShell command line and script content. Check the temporary directory for additional suspicious files. Determine if this is a legitimate administrative script or a malicious payload.

## Variations (fields that differ from the rule above)

### PowerShell script executed from a temporary directory by an untrusted parent process
Sev: Low
