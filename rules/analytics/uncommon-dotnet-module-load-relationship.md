# Uncommon DotNet module load relationship

ID: analytics/uncommon-dotnet-module-load-relationship
Severity: Informational
Type: analytics_bioc
MITRE: Reflective Code Loading (T1620)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

A signed process that usually doesn't use DotNet loaded a common DotNet module.

## Goal

Adversaries may reflectively load DotNet code into a process to conceal execution of malicious payloads.

## Response

Investigate the actor process for potential malicious activity. Check for recently installed services that may load DotNet modules.
