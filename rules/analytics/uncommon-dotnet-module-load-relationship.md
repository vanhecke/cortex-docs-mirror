# Uncommon DotNet module load relationship
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Reflective Code Loading (T1620)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-dotnet-module-load-relationship

## Description

A signed process that usually doesn't use DotNet loaded a common DotNet module.

## Attacker's goals

Adversaries may reflectively load DotNet code into a process to conceal execution of malicious payloads.

## Investigative actions

Investigate the actor process for potential malicious activity. Check for recently installed services that may load DotNet modules.
