# Globally uncommon root-domain port combination from a signed process

ID: analytics/globally-uncommon-root-domain-port-combination-from-a-signed-process
Severity: Low
Type: analytics_bioc
MITRE: System Binary Proxy Execution (T1218), Application Layer Protocol (T1071)
Tactics: Stealth (TA0005), Command and Control (TA0011)
Data sources: XDR Agent
Tags: Global Anomaly Analytics

A signed process connected to an external domain on a specific port that, on a global level, it usually doesn't connect to.

## Goal

Attackers may use various methods to execute code in the context of a signed process to avoid detection.

## Response

Check the destination domain reputation. Check if the actor process loaded a suspicious dll before the alert. Check if the actor process was injected before the alert. Check if the process execution and connections are legitimate.

## Variation 1: Globally uncommon root-domain port combination from an injected thread in a signed process

Name: Globally uncommon root-domain port combination from an injected thread in a signed process
Severity: High
Description: An injected thread in a signed process connected to an external domain on a specific port that, on a global level, it usually doesn't connect to.
MITRE: System Binary Proxy Execution (T1218), Application Layer Protocol (T1071), Process Injection (T1055)

## Variation 2: Globally uncommon root-domain port combination from a signed process

Severity: High

## Variation 3: Globally uncommon root-domain port combination from a signed process

Severity: High

## Variation 4: Globally uncommon root-domain port combination from a signed process

Severity: Medium
