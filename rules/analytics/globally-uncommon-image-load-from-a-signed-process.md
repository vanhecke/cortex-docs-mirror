# Globally uncommon image load from a signed process
Sev: Informational
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution (T1218); Hijack Execution Flow: DLL (T1574.001)
ReqData: XDR Agent
Tags: Global Anomaly Analytics, DLL Hijacking Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/globally-uncommon-image-load-from-a-signed-process

## Description

A signed process loaded a DLL that, on a global level, it usually doesn't load.

## Attacker's goals

Attackers may use various methods to execute code in the context of a signed process to avoid detection.

## Investigative actions

Check if the actor process loaded a suspicious DLL before the alert. Check if the actor process was injected before the alert. Check if the process execution and connections are legitimate.

## Variations (fields that differ from the rule above)

### Globally uncommon image load from a signed process from a known vendor
Sev: Medium

### Globally uncommon unsigned image side loaded to a signed process
Sev: Medium

**Description:**
A signed process side loaded an unsigned DLL that, on a global level, it usually doesn't load.

### Globally uncommon and very rare image load from a signed process
Sev: Medium

### Globally uncommon image load from an injected thread in a signed process
Sev: Low
Tech: System Binary Proxy Execution (T1218); Hijack Execution Flow: DLL (T1574.001); Process Injection (T1055)

**Description:**
An injected thread in a signed process loaded a DLL that, on a global level, it usually doesn't load.

### Globally uncommon DLL was downloaded from an uncommon source and loaded by a signed process
Sev: Low
