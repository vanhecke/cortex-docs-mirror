# Unsigned DLL Side-Loading
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hijack Execution Flow: DLL (T1574.001)
ReqData: XDR Agent
Tags: DLL Hijacking Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unsigned-dll-side-loading

## Description

A signed process loaded an unsigned and rare module from the same folder.

## Attacker's goals

An attacker is attempting to load an untrusted module into a trusted context to avoid detection, gain persistence or to perform privilege escalation.

## Investigative actions

Investigate the loaded module to verify if it is malicious. Investigate if the loading process and the loaded module reside in legitimate locations.

## Variations (fields that differ from the rule above)

### DLL Side-Loading of module bearing an invalid Microsoft signature
Sev: High

### Unsigned DLL Side-Loading triggered by a rarely-seen remote-management tool
Sev: Medium

### Unsigned DLL Side-Loading by a rarely-seen security-vendor-signed process
Sev: Medium

### Unsigned DLL Side-Loading of a Windows system DLL name
Sev: Medium

### Unsigned DLL Side-Loading of a commonly-abused third-party DLL name
Sev: Medium

### Unsigned DLL Side-Loading to a signed Microsoft process by an AI agent
Sev: Medium

### Unsigned DLL Side-Loading to a signed Microsoft process by a rare causality actor
Sev: Medium

### Unsigned DLL Side-Loading by a locally rare but globally common non-Microsoft process
Sev: Medium

### Unsigned DLL Side-Loading by a rarely-seen process masquerading as a known module load
Sev: Low

### Unsigned DLL Side-Loading to a signed Microsoft process
Sev: Low

### Unsigned DLL Side-Loading - DLL downloaded from an uncommon source
Sev: Low

### Unsigned high entropy DLL Side-Loading by untrusted causality actor
Sev: Low

### Unsigned DLL Side-Loading which was executed by a scheduled task
Sev: Low

### Unsigned DLL Side-Loading by a locally rare but globally common process
Sev: Low

### Unsigned DLL Side-Loading from a user-writable folder by a globally rare process path
Sev: Low

### Unsigned DLL Side-Loading triggered by a remote causality actor
Sev: Low
