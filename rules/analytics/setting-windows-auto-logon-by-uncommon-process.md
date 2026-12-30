# Setting Windows Auto Logon by uncommon process

ID: analytics/setting-windows-auto-logon-by-uncommon-process
Severity: Low
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Setting Windows Auto Logon by uncommon process.

## Goal

Adversary may attempt to set auto logon for persistence and privilege escalation.

## Response

Investigate the process that set or create the registry key.
