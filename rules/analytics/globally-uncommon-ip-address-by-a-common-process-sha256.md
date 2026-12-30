# Globally uncommon IP address by a common process (sha256)

ID: analytics/globally-uncommon-ip-address-by-a-common-process-sha256
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: Global Anomaly Analytics

A process with a common sha256 connected to an external IP address that, on a global level, it usually doesn't connect to.

## Goal

Attackers may use various methods to execute code from the context of another process to avoid detection.

## Response

Check the destination IP address reputation. Check if the actor process loaded a suspicious DLL before the alert. Check if the actor process was injected before the alert. Check if the process execution and connections are legitimate.

## Variation 1: Globally uncommon IP address by a common process (sha256) from an injected thread

Name: Globally uncommon IP address by a common process (sha256) from an injected thread
Severity: High
MITRE: Application Layer Protocol (T1071), Process Injection (T1055)
Tactics: Command and Control (TA0011), Stealth (TA0005)

## Variation 2: Globally uncommon IP address by a common process (sha256) from a known vendor

Name: Globally uncommon IP address by a common process (sha256) from a known vendor
Severity: Medium

## Variation 3: Globally uncommon and very rare IP address by a common process (sha256)

Name: Globally uncommon and very rare IP address by a common process (sha256)
Severity: Medium

## Variation 4: Globally uncommon and a rare IP address by a common process (sha256)

Name: Globally uncommon and a rare IP address by a common process (sha256)
Severity: Low
