# New addition to Windows Defender exclusion list

ID: analytics/new-addition-to-windows-defender-exclusion-list
Severity: Low
Type: analytics_bioc
MITRE: Hide Artifacts: File/Path Exclusions (T1564.012), Disable or Modify Tools (T1685)
Tactics: Stealth (TA0005), Defense Impairment (TA0112)
Data sources: XDR Agent

Windows Defender keeps the exclusion list in the registry, and any addition to it will cause it to ignore a process, path or file extension.

## Goal

Gain code execution on the host and evade security controls.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the excluded object type (process, path or extension) and nature. Check if the excluded object is malicious.

## Variation 1: New addition to Windows Defender exclusion list from an unsigned process

Name: New addition to Windows Defender exclusion list from an unsigned process
Severity: Medium
