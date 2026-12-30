# Phantom DLL Loading

ID: analytics/phantom-dll-loading
Severity: Medium
Type: analytics_bioc
MITRE: Hijack Execution Flow: DLL (T1574.001)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: DLL Hijacking Analytics

An attacker might leverage existing processes missing module loads to load malicious code into trusted processes.

## Goal

An attacker is attempting to load untrusted code into trusted contexts to avoid detection, persist or escalate privileges.

## Response

Investigate the loaded module and verify if it is malicious.

## Variation 1: Phantom DLL Loading was used to load a DLL into a process after it was extracted from an internet-downloaded archive

Name: Phantom DLL Loading was used to load a DLL into a process after it was extracted from an internet-downloaded archive
Severity: High

## Variation 2: Phantom DLL Loading was used to load a DLL into a process after it was downloaded from an uncommon source

Name: Phantom DLL Loading was used to load a DLL into a process after it was downloaded from an uncommon source
Severity: High
