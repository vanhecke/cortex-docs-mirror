# Setting Windows Auto Logon by uncommon process
Sev: Low
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/setting-windows-auto-logon-by-uncommon-process

## Description

Setting Windows Auto Logon by uncommon process.

## Attacker's goals

Adversary may attempt to set auto logon for persistence and privilege escalation.

## Investigative actions

Investigate the process that set or create the registry key.
