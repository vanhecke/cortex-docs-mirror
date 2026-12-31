# Globally uncommon root-domain port combination by a common process (sha256)
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: XDR Agent
Tags: Global Anomaly Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/globally-uncommon-root-domain-port-combination-by-a-common-process-sha256

## Description

A process with a common sha256 connected to an external domain in a specific port that, on a global level, it usually doesn't connect to.

## Attacker's goals

Attackers may use various methods to execute code from the context of another process to avoid detection.

## Investigative actions

Check if the actor process loaded a suspicious DLL before the alert. Check if the actor process was injected before the alert. Check if the process execution and connections are legitimate.

## Variations (fields that differ from the rule above)

### Globally uncommon root-domain port combination by a common process (sha256) from an injected thread
Sev: High
Tactic: Command and Control (TA0011); Stealth (TA0005)
Tech: Application Layer Protocol (T1071); Process Injection (T1055)

### Globally uncommon and very rare root-domain port combination by a common process (sha256)
Sev: Medium

### Globally uncommon root-domain port combination by a common process (sha256) from a known vendor
Sev: Medium

### Globally uncommon and rare root-domain port combination by a common process (sha256)
Sev: Low
