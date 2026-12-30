# Globally uncommon IP address connection from a signed process

ID: analytics/globally-uncommon-ip-address-connection-from-a-signed-process
Severity: Informational
Type: analytics_bioc
MITRE: System Binary Proxy Execution (T1218), Application Layer Protocol (T1071)
Tactics: Stealth (TA0005), Command and Control (TA0011)
Data sources: XDR Agent
Tags: Global Anomaly Analytics

A signed process connected to an external IP address that, on a global level, it usually doesn't connect to.

## Goal

Attackers may use various methods to execute code in the context of a signed process to avoid detection.

## Response

Verify the destination IP address reputation. Check whether the actor process loaded a suspicious DLL before the alert. Check if the actor process was injected before the alert. Verify whether the process execution and connections are legitimate.

## Variation 1: Globally uncommon IP address connection from an injected thread in a signed process

Name: Globally uncommon IP address connection from an injected thread in a signed process
Severity: Medium
Description: An injected thread in a signed process connected to an external IP address that, on a global level, it usually doesn't connect to.
MITRE: System Binary Proxy Execution (T1218), Application Layer Protocol (T1071), Process Injection (T1055)

## Variation 2: Globally uncommon IP address connection from a signed process from a known vendor

Name: Globally uncommon IP address connection from a signed process from a known vendor
Severity: Medium

## Variation 3: Globally uncommon and very rare IP address connection from a signed process

Name: Globally uncommon and very rare IP address connection from a signed process
Severity: Low
