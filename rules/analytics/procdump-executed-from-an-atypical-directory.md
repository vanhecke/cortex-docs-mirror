# Procdump executed from an atypical directory
Sev: Medium
Tactic: Stealth (TA0005); Credential Access (TA0006)
Tech: Hide Artifacts: Hidden Files and Directories (T1564.001); OS Credential Dumping: LSASS Memory (T1003.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/procdump-executed-from-an-atypical-directory

## Description

Procdump.exe is a SysInternals tool used to dump process memory; it can be used to dump lsass.exe memory to extract credentials.

## Attacker's goals

Attackers may attempt to dump the memory of sensitive processes.

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Procdump executed from an atypical directory by an AI agent
