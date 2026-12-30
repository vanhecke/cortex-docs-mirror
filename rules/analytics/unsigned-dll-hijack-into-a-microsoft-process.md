# Unsigned DLL Hijack into a Microsoft process

ID: analytics/unsigned-dll-hijack-into-a-microsoft-process
Severity: Informational
Type: analytics_bioc
MITRE: Hijack Execution Flow: DLL (T1574.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: DLL Hijacking Analytics

An unsigned DLL was loaded into a Microsoft signed process. It is not common for the DLL to be loaded into Microsoft processes, which might indicate an attacker performing DLL Hijacking.

## Goal

An attacker is attempting to load an untrusted module into a trusted context to avoid detection, gain persistence or to perform privilege escalation.

## Response

Investigate the loaded module to verify if it is malicious. Investigate if the loading process and the loaded module reside in legitimate locations.

## Variation 1: Unsigned DLL Hijack into a recently created Microsoft process which commonly loads the module as signed

Name: Unsigned DLL Hijack into a recently created Microsoft process which commonly loads the module as signed
Severity: Medium
Description: An unsigned DLL was loaded into a Microsoft signed process. It is not common for the DLL to be loaded into Microsoft processes, which might indicate an attacker performing DLL Hijacking. In addition, The Microsoft process which commonly loads the module as signed,had loaded the module as unsigned, which might indicate an attacker targeting a popular module name.

## Variation 2: Rare and unsigned DLL into an injected Microsoft process by an AI agent

Name: Rare and unsigned DLL into an injected Microsoft process by an AI agent
Severity: Medium

## Variation 3: Rare and unsigned DLL into an injected Microsoft process

Name: Rare and unsigned DLL into an injected Microsoft process
Severity: Medium

## Variation 4: Unsigned DLL Hijack of a low entropy DLL into a Microsoft process

Name: Unsigned DLL Hijack of a low entropy DLL into a Microsoft process
Severity: Low

## Variation 5: Unsigned DLL Hijack of a high entropy DLL into a Microsoft process

Name: Unsigned DLL Hijack of a high entropy DLL into a Microsoft process
Severity: Low

## Variation 6: Unsigned DLL Hijack into a Microsoft process - the DLL downloaded from an uncommon source

Name: Unsigned DLL Hijack into a Microsoft process - the DLL downloaded from an uncommon source
Severity: Low

## Variation 7: Unsigned DLL Hijack into a recently created Microsoft process

Name: Unsigned DLL Hijack into a recently created Microsoft process
Severity: Low

## Variation 8: Unsigned DLL Hijack into a Microsoft process which was executed by a scheduled task

Name: Unsigned DLL Hijack into a Microsoft process which was executed by a scheduled task
Severity: Low
