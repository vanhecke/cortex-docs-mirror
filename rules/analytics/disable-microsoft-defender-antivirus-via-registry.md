# Disable Microsoft Defender Antivirus via registry
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/disable-microsoft-defender-antivirus-via-registry

## Description

Disable Microsoft Defender Antivirus via registry.

## Attacker's goals

Adversary may attempt to disable defender antivirus to execute malicious tools and move through the network without triggering alarms.

## Investigative actions

Investigate the process that set or create the registry key.
