# A rare file path was added to the AppInit_DLLs registry value

ID: analytics/a-rare-file-path-was-added-to-the-appinit_dlls-registry-value
Severity: Low
Type: analytics_bioc
MITRE: Event Triggered Execution (T1546)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Injection Analytics

A rare file path was added to AppInit_DLLs registry value.

## Goal

Establish persistence and/or elevate privileges by injecting malicious content triggered by AppInit DLLs loaded into processes.

## Response

Investigate the path of the modified value. Investigate the causality actor process which initiated the activity.

## Variation 1: A rare file path was added to the AppInit_DLLs registry valueusing a manual registry tool

Name: A rare file path was added to the AppInit_DLLs registry valueusing a manual registry tool
Severity: Medium

## Variation 2: A rare file path was added to the AppInit_DLLs registry valuewith a commonly abused path

Name: A rare file path was added to the AppInit_DLLs registry valuewith a commonly abused path
Severity: Medium
