# PowerShell script executed from a temporary directory

ID: analytics/powershell-script-executed-from-a-temporary-directory
Severity: Informational
Type: analytics_bioc
MITRE: Data Staged: Local Data Staging (T1074.001)
Tactics: Collection (TA0009)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

An attacker may try to avoid detection by executing a PowerShell script from a temporary directory.

## Goal

Execute malicious PowerShell scripts from a temporary directory to avoid detection.

## Response

Review the full PowerShell command line and script content. Check the temporary directory for additional suspicious files. Determine if this is a legitimate administrative script or a malicious payload.

## Variation 1: PowerShell script executed from a temporary directory by an untrusted parent process

Name: PowerShell script executed from a temporary directory by an untrusted parent process
Severity: Low
