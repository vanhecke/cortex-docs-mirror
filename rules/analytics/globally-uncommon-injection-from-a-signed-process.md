# Globally uncommon injection from a signed process
Sev: Informational
Tactic: Stealth (TA0005); Persistence (TA0003)
Tech: System Binary Proxy Execution (T1218); Process Injection (T1055); Compromise Host Software Binary (T1554)
ReqData: XDR Agent
Tags: Injection Analytics, Global Anomaly Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/globally-uncommon-injection-from-a-signed-process

## Description

A signed process injected into another process that it does not normally target at a global level.

## Attacker's goals

Attackers may use various methods to execute code in the context of a signed process to avoid detection.

## Investigative actions

Check if the actor process loaded a suspicious DLL before the alert. Check if the actor process was injected before the alert. Check if the process execution and connections are legitimate.

## Variations (fields that differ from the rule above)

### Globally uncommon suspicious injection from a signed process
Sev: Medium

**Description:**
A non-injected thread in a signed process with a suspicious injection type injected into another process that it does not normally target at a global level.

### Globally uncommon injection from a signed process which was executed by a scheduled task
Sev: Low

### Globally uncommon injection from a signed process
Sev: Low
