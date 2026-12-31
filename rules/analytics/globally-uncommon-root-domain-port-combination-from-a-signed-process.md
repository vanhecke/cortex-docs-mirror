# Globally uncommon root-domain port combination from a signed process
Sev: Low
Tactic: Stealth (TA0005); Command and Control (TA0011)
Tech: System Binary Proxy Execution (T1218); Application Layer Protocol (T1071)
ReqData: XDR Agent
Tags: Global Anomaly Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/globally-uncommon-root-domain-port-combination-from-a-signed-process

## Description

A signed process connected to an external domain on a specific port that, on a global level, it usually doesn't connect to.

## Attacker's goals

Attackers may use various methods to execute code in the context of a signed process to avoid detection.

## Investigative actions

Check the destination domain reputation. Check if the actor process loaded a suspicious dll before the alert. Check if the actor process was injected before the alert. Check if the process execution and connections are legitimate.

## Variations (fields that differ from the rule above)

### Globally uncommon root-domain port combination from an injected thread in a signed process
Sev: High
Tech: System Binary Proxy Execution (T1218); Application Layer Protocol (T1071); Process Injection (T1055)

**Description:**
An injected thread in a signed process connected to an external domain on a specific port that, on a global level, it usually doesn't connect to.

### Globally uncommon root-domain port combination from a signed process
Sev: High

### Globally uncommon root-domain port combination from a signed process
Sev: High

### Globally uncommon root-domain port combination from a signed process
Sev: Medium
