# A rare file path was added to the AppInit_DLLs registry value
Sev: Low
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Event Triggered Execution (T1546)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Injection Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-rare-file-path-was-added-to-the-appinit_dlls-registry-value

## Description

A rare file path was added to AppInit_DLLs registry value.

## Attacker's goals

Establish persistence and/or elevate privileges by injecting malicious content triggered by AppInit DLLs loaded into processes.

## Investigative actions

Investigate the path of the modified value. Investigate the causality actor process which initiated the activity.

## Variations (fields that differ from the rule above)

### A rare file path was added to the AppInit_DLLs registry valueusing a manual registry tool
Sev: Medium

### A rare file path was added to the AppInit_DLLs registry valuewith a commonly abused path
Sev: Medium
