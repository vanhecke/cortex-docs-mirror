# Unsigned process running from a temporary directory

ID: analytics/unsigned-process-running-from-a-temporary-directory
Severity: Informational
Type: analytics_bioc
MITRE: Hide Artifacts: Hidden Files and Directories (T1564.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Malware often runs from a temporary folder.

## Goal

Evade detection by staging and executing unsigned malware from a temporary directory.

## Response

Investigate the unsigned process. Verify whether the process is legitimate (e.g., an installer extracting to %TEMP%) or potentially malicious. Review the parent process command line and the causality chain. Check the SHA256 of the unsigned binary against threat intelligence.

## Variation 1: Unsigned process running from a temporary directory spawned by an untrusted parent process

Name: Unsigned process running from a temporary directory spawned by an untrusted parent process
Severity: Low
