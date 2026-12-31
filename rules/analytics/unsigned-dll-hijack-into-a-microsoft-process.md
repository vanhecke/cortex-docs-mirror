# Unsigned DLL Hijack into a Microsoft process
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hijack Execution Flow: DLL (T1574.001)
ReqData: XDR Agent
Tags: DLL Hijacking Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unsigned-dll-hijack-into-a-microsoft-process

## Description

An unsigned DLL was loaded into a Microsoft signed process. It is not common for the DLL to be loaded into Microsoft processes, which might indicate an attacker performing DLL Hijacking.

## Attacker's goals

An attacker is attempting to load an untrusted module into a trusted context to avoid detection, gain persistence or to perform privilege escalation.

## Investigative actions

Investigate the loaded module to verify if it is malicious. Investigate if the loading process and the loaded module reside in legitimate locations.

## Variations (fields that differ from the rule above)

### Unsigned DLL Hijack into a recently created Microsoft process which commonly loads the module as signed
Sev: Medium

**Description:**
An unsigned DLL was loaded into a Microsoft signed process. It is not common for the DLL to be loaded into Microsoft processes, which might indicate an attacker performing DLL Hijacking. In addition, The Microsoft process which commonly loads the module as signed,had loaded the module as unsigned, which might indicate an attacker targeting a popular module name.

### Rare and unsigned DLL into an injected Microsoft process by an AI agent
Sev: Medium

### Rare and unsigned DLL into an injected Microsoft process
Sev: Medium

### Unsigned DLL Hijack of a low entropy DLL into a Microsoft process
Sev: Low

### Unsigned DLL Hijack of a high entropy DLL into a Microsoft process
Sev: Low

### Unsigned DLL Hijack into a Microsoft process - the DLL downloaded from an uncommon source
Sev: Low

### Unsigned DLL Hijack into a recently created Microsoft process
Sev: Low

### Unsigned DLL Hijack into a Microsoft process which was executed by a scheduled task
Sev: Low
