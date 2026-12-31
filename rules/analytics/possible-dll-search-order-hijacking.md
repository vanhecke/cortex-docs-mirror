# Possible DLL Search Order Hijacking
Sev: Low
Tactic: Stealth (TA0005)
Tech: Hijack Execution Flow: DLL (T1574.001); Hijack Execution Flow: Path Interception by PATH Environment Variable (T1574.007); Hijack Execution Flow: Path Interception by Unquoted Path (T1574.009); Hijack Execution Flow: Path Interception by Search Order Hijacking (T1574.008)
ReqData: XDR Agent
Tags: DLL Hijacking Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-dll-search-order-hijacking

## Description

An attacker might abuse the Windows DLL search order to trigger known, signed processes to load the attacker's malicious module.

## Attacker's goals

An attacker is attempting to load an untrusted module into a trusted context to avoid detection, gain persistence or to perform privilege escalation.

## Investigative actions

Investigate the loaded module to verify if it is malicious. Investigate if the loading process and the loaded module reside in legitimate locations.

## Variations (fields that differ from the rule above)

### Possible DLL Search Order Hijacking by DLL Substitution
Tech: Hijack Execution Flow: DLL (T1574.001); Hijack Execution Flow: Path Interception by PATH Environment Variable (T1574.007); Hijack Execution Flow: Path Interception by Unquoted Path (T1574.009); Hijack Execution Flow: Path Interception by Search Order Hijacking (T1574.008); Masquerading (T1036); Masquerading: Match Legitimate Resource Name or Location (T1036.005)

### Possible DLL Search Order Hijacking - DLL extracted from an internet-downloaded archive

### Possible DLL Search Order Hijacking - DLL downloaded from an uncommon source
