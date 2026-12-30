# Rare Unix process divided files by size

ID: analytics/rare-unix-process-divided-files-by-size
Severity: Informational
Type: analytics_bioc
MITRE: Data Transfer Size Limits (T1030)
Tactics: Exfiltration (TA0010)
Data sources: XDR Agent

A file was divided into sub-files by size limit by a rare process.

## Goal

This may assist an attacker to exfiltrate sensitive information.

## Response

Check if the user normally uses this capability. Check if this capability is used often on this endpoint.
