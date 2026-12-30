# Unsigned DLL Side-Loading

ID: analytics/unsigned-dll-side-loading
Severity: Informational
Type: analytics_bioc
MITRE: Hijack Execution Flow: DLL (T1574.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: DLL Hijacking Analytics

A signed process loaded an unsigned and rare module from the same folder.

## Goal

An attacker is attempting to load an untrusted module into a trusted context to avoid detection, gain persistence or to perform privilege escalation.

## Response

Investigate the loaded module to verify if it is malicious. Investigate if the loading process and the loaded module reside in legitimate locations.

## Variation 1: DLL Side-Loading of module bearing an invalid Microsoft signature

Name: DLL Side-Loading of module bearing an invalid Microsoft signature
Severity: High

## Variation 2: Unsigned DLL Side-Loading triggered by a rarely-seen remote-management tool

Name: Unsigned DLL Side-Loading triggered by a rarely-seen remote-management tool
Severity: Medium

## Variation 3: Unsigned DLL Side-Loading by a rarely-seen security-vendor-signed process

Name: Unsigned DLL Side-Loading by a rarely-seen security-vendor-signed process
Severity: Medium

## Variation 4: Unsigned DLL Side-Loading of a Windows system DLL name

Name: Unsigned DLL Side-Loading of a Windows system DLL name
Severity: Medium

## Variation 5: Unsigned DLL Side-Loading of a commonly-abused third-party DLL name

Name: Unsigned DLL Side-Loading of a commonly-abused third-party DLL name
Severity: Medium

## Variation 6: Unsigned DLL Side-Loading to a signed Microsoft process by an AI agent

Name: Unsigned DLL Side-Loading to a signed Microsoft process by an AI agent
Severity: Medium

## Variation 7: Unsigned DLL Side-Loading to a signed Microsoft process by a rare causality actor

Name: Unsigned DLL Side-Loading to a signed Microsoft process by a rare causality actor
Severity: Medium

## Variation 8: Unsigned DLL Side-Loading by a locally rare but globally common non-Microsoft process

Name: Unsigned DLL Side-Loading by a locally rare but globally common non-Microsoft process
Severity: Medium

## Variation 9: Unsigned DLL Side-Loading by a rarely-seen process masquerading as a known module load

Name: Unsigned DLL Side-Loading by a rarely-seen process masquerading as a known module load
Severity: Low

## Variation 10: Unsigned DLL Side-Loading to a signed Microsoft process

Name: Unsigned DLL Side-Loading to a signed Microsoft process
Severity: Low

## Variation 11: Unsigned DLL Side-Loading - DLL downloaded from an uncommon source

Name: Unsigned DLL Side-Loading - DLL downloaded from an uncommon source
Severity: Low

## Variation 12: Unsigned high entropy DLL Side-Loading by untrusted causality actor

Name: Unsigned high entropy DLL Side-Loading by untrusted causality actor
Severity: Low

## Variation 13: Unsigned DLL Side-Loading which was executed by a scheduled task

Name: Unsigned DLL Side-Loading which was executed by a scheduled task
Severity: Low

## Variation 14: Unsigned DLL Side-Loading by a locally rare but globally common process

Name: Unsigned DLL Side-Loading by a locally rare but globally common process
Severity: Low

## Variation 15: Unsigned DLL Side-Loading from a user-writable folder by a globally rare process path

Name: Unsigned DLL Side-Loading from a user-writable folder by a globally rare process path
Severity: Low

## Variation 16: Unsigned DLL Side-Loading triggered by a remote causality actor

Name: Unsigned DLL Side-Loading triggered by a remote causality actor
Severity: Low
