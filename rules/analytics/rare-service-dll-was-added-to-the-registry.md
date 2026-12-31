# Rare service DLL was added to the registry
Sev: Low
Tactic: Stealth (TA0005); Persistence (TA0003)
Tech: Masquerading: Masquerade Task or Service (T1036.004); Create or Modify System Process: Windows Service (T1543.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Malicious Service Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-service-dll-was-added-to-the-registry

## Description

A service was added as a dll, which will be executed by svchost.exe. This is a stealthy technique attackers use to persist their malware.

## Attacker's goals

Masquerade execution on the host using a benign Windows process and achieve persistence.

## Investigative actions

Investigate the suspicious DLL and check for malicious content. Go to the service registry key and investigate it to find the associated executable that runs the service. Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Rare service DLL was added to the registry from an injected thread
Sev: Medium

### Rare service DLL was added to the registry from a rare unsigned actor process
Sev: High
