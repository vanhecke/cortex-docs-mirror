# Suspicious active setup registered
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution: Active Setup (T1547.014)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-active-setup-registered

## Description

The endpoint registered a new active setup, which may be used to gain persistence on the host by loading libraries into the time management service.

## Attacker's goals

Gain persistence using the legitimate windows active setup mechanism, which executes binary on system startup.

## Investigative actions

Verify if the registered binary is malicious. Check if the installing software is a malicious binary.
