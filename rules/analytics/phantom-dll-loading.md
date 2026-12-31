# Phantom DLL Loading
Sev: Medium
Tactic: Execution (TA0002)
Tech: Hijack Execution Flow: DLL (T1574.001)
ReqData: XDR Agent
Tags: DLL Hijacking Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/phantom-dll-loading

## Description

An attacker might leverage existing processes missing module loads to load malicious code into trusted processes.

## Attacker's goals

An attacker is attempting to load untrusted code into trusted contexts to avoid detection, persist or escalate privileges.

## Investigative actions

Investigate the loaded module and verify if it is malicious.

## Variations (fields that differ from the rule above)

### Phantom DLL Loading was used to load a DLL into a process after it was extracted from an internet-downloaded archive
Sev: High

### Phantom DLL Loading was used to load a DLL into a process after it was downloaded from an uncommon source
Sev: High
