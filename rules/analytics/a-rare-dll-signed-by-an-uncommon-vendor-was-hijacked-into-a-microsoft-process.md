# A rare DLL, signed by an uncommon vendor, was hijacked into a Microsoft process
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hijack Execution Flow: DLL (T1574.001)
ReqData: XDR Agent
Tags: DLL Hijacking Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-rare-dll-signed-by-an-uncommon-vendor-was-hijacked-into-a-microsoft-process

## Description

A signed DLL was loaded into a Microsoft-signed process. This DLL hash and signature vendor are rare, which might indicate an attacker performing DLL hijacking.

## Attacker's goals

An attacker is attempting to load an untrusted module into a trusted context to avoid detection, gain persistence or to perform privilege escalation.

## Investigative actions

Investigate the loaded module to verify if it is malicious. Investigate if the loading process and the loaded module reside in legitimate locations.

## Variations (fields that differ from the rule above)

### A rare DLL, signed by an uncommon vendor, was hijacked into an injected Microsoft process
Sev: Medium

### A rare DLL, signed by an uncommon vendor, was hijacked into a Microsoft process which was executed by untrusted causality actor
Sev: Medium

### A rare DLL, signed by an uncommon vendor, was downloaded from an uncommon source and was loaded into Microsoft process
Sev: Low

### A rare DLL, signed by a rarely seen vendor, was hijacked into a Microsoft process
Sev: Low

### A rare and high entropy DLL, signed by an uncommon vendor, was hijacked into a Microsoft process
Sev: Low

### A rare DLL, signed by an uncommon vendor, was hijacked into a newly created Microsoft process
Sev: Low

### A rare DLL, signed by an uncommon vendor, was sideloaded into a Microsoft process
Sev: Low

### A rare DLL, signed by an uncommon vendor, was hijacked into a Microsoft process which was executed by a scheduled task
Sev: Low
