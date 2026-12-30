# SCCM log files enumeration

ID: analytics/sccm-log-files-enumeration
Severity: Informational
Type: analytics
MITRE: Log Enumeration (T1654)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Microsoft SCCM Analytics

Multiple local SCCM logs were accessed within a short period of time.

## Goal

Enumerate data about the SCCM configuration, infrastructure and deployments.

## Response

Check suspicious network connections from the process or host. Check if the user account that initiated the enumeration is supposed to access these files.

## Variation 1: Suspicious SCCM log files enumeration

Name: Suspicious SCCM log files enumeration
Severity: Low
Description: Multiple local SCCM logs were abnormally accessed within a short period of time.
