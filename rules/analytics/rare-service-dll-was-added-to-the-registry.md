# Rare service DLL was added to the registry

ID: analytics/rare-service-dll-was-added-to-the-registry
Severity: Low
Type: analytics_bioc
MITRE: Masquerading: Masquerade Task or Service (T1036.004), Create or Modify System Process: Windows Service (T1543.003)
Tactics: Stealth (TA0005), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Malicious Service Analytics

A service was added as a dll, which will be executed by svchost.exe. This is a stealthy technique attackers use to persist their malware.

## Goal

Masquerade execution on the host using a benign Windows process and achieve persistence.

## Response

Investigate the suspicious DLL and check for malicious content. Go to the service registry key and investigate it to find the associated executable that runs the service. Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Rare service DLL was added to the registry from an injected thread

Name: Rare service DLL was added to the registry from an injected thread
Severity: Medium

## Variation 2: Rare service DLL was added to the registry from a rare unsigned actor process

Name: Rare service DLL was added to the registry from a rare unsigned actor process
Severity: High
