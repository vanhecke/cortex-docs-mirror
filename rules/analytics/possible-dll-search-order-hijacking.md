# Possible DLL Search Order Hijacking

ID: analytics/possible-dll-search-order-hijacking
Severity: Low
Type: analytics_bioc
MITRE: Hijack Execution Flow: DLL (T1574.001), Hijack Execution Flow: Path Interception by PATH Environment Variable (T1574.007), Hijack Execution Flow: Path Interception by Unquoted Path (T1574.009), Hijack Execution Flow: Path Interception by Search Order Hijacking (T1574.008)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: DLL Hijacking Analytics

An attacker might abuse the Windows DLL search order to trigger known, signed processes to load the attacker's malicious module.

## Goal

An attacker is attempting to load an untrusted module into a trusted context to avoid detection, gain persistence or to perform privilege escalation.

## Response

Investigate the loaded module to verify if it is malicious. Investigate if the loading process and the loaded module reside in legitimate locations.

## Variation 1: Possible DLL Search Order Hijacking by DLL Substitution

Name: Possible DLL Search Order Hijacking by DLL Substitution
MITRE: Hijack Execution Flow: DLL (T1574.001), Hijack Execution Flow: Path Interception by PATH Environment Variable (T1574.007), Hijack Execution Flow: Path Interception by Unquoted Path (T1574.009), Hijack Execution Flow: Path Interception by Search Order Hijacking (T1574.008), Masquerading (T1036), Masquerading: Match Legitimate Resource Name or Location (T1036.005)

## Variation 2: Possible DLL Search Order Hijacking - DLL extracted from an internet-downloaded archive

Name: Possible DLL Search Order Hijacking - DLL extracted from an internet-downloaded archive

## Variation 3: Possible DLL Search Order Hijacking - DLL downloaded from an uncommon source

Name: Possible DLL Search Order Hijacking - DLL downloaded from an uncommon source
