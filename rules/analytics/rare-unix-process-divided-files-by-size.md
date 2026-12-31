# Rare Unix process divided files by size
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Data Transfer Size Limits (T1030)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-unix-process-divided-files-by-size

## Description

A file was divided into sub-files by size limit by a rare process.

## Attacker's goals

This may assist an attacker to exfiltrate sensitive information.

## Investigative actions

Check if the user normally uses this capability. Check if this capability is used often on this endpoint.
