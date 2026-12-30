# Procdump executed from an atypical directory

ID: analytics/procdump-executed-from-an-atypical-directory
Severity: Medium
Type: analytics_bioc
MITRE: Hide Artifacts: Hidden Files and Directories (T1564.001), OS Credential Dumping: LSASS Memory (T1003.001)
Tactics: Stealth (TA0005), Credential Access (TA0006)
Data sources: XDR Agent

Procdump.exe is a SysInternals tool used to dump process memory; it can be used to dump lsass.exe memory to extract credentials.

## Goal

Attackers may attempt to dump the memory of sensitive processes.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Procdump executed from an atypical directory by an AI agent

Name: Procdump executed from an atypical directory by an AI agent
