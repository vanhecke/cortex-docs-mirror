# Globally uncommon image load from a signed process

ID: analytics/globally-uncommon-image-load-from-a-signed-process
Severity: Informational
Type: analytics_bioc
MITRE: System Binary Proxy Execution (T1218), Hijack Execution Flow: DLL (T1574.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Global Anomaly Analytics, DLL Hijacking Analytics

A signed process loaded a DLL that, on a global level, it usually doesn't load.

## Goal

Attackers may use various methods to execute code in the context of a signed process to avoid detection.

## Response

Check if the actor process loaded a suspicious DLL before the alert. Check if the actor process was injected before the alert. Check if the process execution and connections are legitimate.

## Variation 1: Globally uncommon image load from a signed process from a known vendor

Name: Globally uncommon image load from a signed process from a known vendor
Severity: Medium

## Variation 2: Globally uncommon unsigned image side loaded to a signed process

Name: Globally uncommon unsigned image side loaded to a signed process
Severity: Medium
Description: A signed process side loaded an unsigned DLL that, on a global level, it usually doesn't load.

## Variation 3: Globally uncommon and very rare image load from a signed process

Name: Globally uncommon and very rare image load from a signed process
Severity: Medium

## Variation 4: Globally uncommon image load from an injected thread in a signed process

Name: Globally uncommon image load from an injected thread in a signed process
Severity: Low
Description: An injected thread in a signed process loaded a DLL that, on a global level, it usually doesn't load.
MITRE: System Binary Proxy Execution (T1218), Hijack Execution Flow: DLL (T1574.001), Process Injection (T1055)

## Variation 5: Globally uncommon DLL was downloaded from an uncommon source and loaded by a signed process

Name: Globally uncommon DLL was downloaded from an uncommon source and loaded by a signed process
Severity: Low
