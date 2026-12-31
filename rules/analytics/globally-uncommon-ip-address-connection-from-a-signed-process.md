# Globally uncommon IP address connection from a signed process
Sev: Informational
Tactic: Stealth (TA0005); Command and Control (TA0011)
Tech: System Binary Proxy Execution (T1218); Application Layer Protocol (T1071)
ReqData: XDR Agent
Tags: Global Anomaly Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/globally-uncommon-ip-address-connection-from-a-signed-process

## Description

A signed process connected to an external IP address that, on a global level, it usually doesn't connect to.

## Attacker's goals

Attackers may use various methods to execute code in the context of a signed process to avoid detection.

## Investigative actions

Verify the destination IP address reputation. Check whether the actor process loaded a suspicious DLL before the alert. Check if the actor process was injected before the alert. Verify whether the process execution and connections are legitimate.

## Variations (fields that differ from the rule above)

### Globally uncommon IP address connection from an injected thread in a signed process
Sev: Medium
Tech: System Binary Proxy Execution (T1218); Application Layer Protocol (T1071); Process Injection (T1055)

**Description:**
An injected thread in a signed process connected to an external IP address that, on a global level, it usually doesn't connect to.

### Globally uncommon IP address connection from a signed process from a known vendor
Sev: Medium

### Globally uncommon and very rare IP address connection from a signed process
Sev: Low
