# A rare DLL, signed by an uncommon vendor, was hijacked into a Microsoft process

ID: analytics/a-rare-dll-signed-by-an-uncommon-vendor-was-hijacked-into-a-microsoft-process
Severity: Informational
Type: analytics_bioc
MITRE: Hijack Execution Flow: DLL (T1574.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: DLL Hijacking Analytics

A signed DLL was loaded into a Microsoft-signed process. This DLL hash and signature vendor are rare, which might indicate an attacker performing DLL hijacking.

## Goal

An attacker is attempting to load an untrusted module into a trusted context to avoid detection, gain persistence or to perform privilege escalation.

## Response

Investigate the loaded module to verify if it is malicious. Investigate if the loading process and the loaded module reside in legitimate locations.

## Variation 1: A rare DLL, signed by an uncommon vendor, was hijacked into an injected Microsoft process

Name: A rare DLL, signed by an uncommon vendor, was hijacked into an injected Microsoft process
Severity: Medium

## Variation 2: A rare DLL, signed by an uncommon vendor, was hijacked into a Microsoft process which was executed by untrusted causality actor

Name: A rare DLL, signed by an uncommon vendor, was hijacked into a Microsoft process which was executed by untrusted causality actor
Severity: Medium

## Variation 3: A rare DLL, signed by an uncommon vendor, was downloaded from an uncommon source and was loaded into Microsoft process

Name: A rare DLL, signed by an uncommon vendor, was downloaded from an uncommon source and was loaded into Microsoft process
Severity: Low

## Variation 4: A rare DLL, signed by a rarely seen vendor, was hijacked into a Microsoft process

Name: A rare DLL, signed by a rarely seen vendor, was hijacked into a Microsoft process
Severity: Low

## Variation 5: A rare and high entropy DLL, signed by an uncommon vendor, was hijacked into a Microsoft process

Name: A rare and high entropy DLL, signed by an uncommon vendor, was hijacked into a Microsoft process
Severity: Low

## Variation 6: A rare DLL, signed by an uncommon vendor, was hijacked into a newly created Microsoft process

Name: A rare DLL, signed by an uncommon vendor, was hijacked into a newly created Microsoft process
Severity: Low

## Variation 7: A rare DLL, signed by an uncommon vendor, was sideloaded into a Microsoft process

Name: A rare DLL, signed by an uncommon vendor, was sideloaded into a Microsoft process
Severity: Low

## Variation 8: A rare DLL, signed by an uncommon vendor, was hijacked into a Microsoft process which was executed by a scheduled task

Name: A rare DLL, signed by an uncommon vendor, was hijacked into a Microsoft process which was executed by a scheduled task
Severity: Low
