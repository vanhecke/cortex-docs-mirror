# Suspicious active setup registered

ID: analytics/suspicious-active-setup-registered
Severity: Informational
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Active Setup (T1547.014)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

The endpoint registered a new active setup, which may be used to gain persistence on the host by loading libraries into the time management service.

## Goal

Gain persistence using the legitimate windows active setup mechanism, which executes binary on system startup.

## Response

Verify if the registered binary is malicious. Check if the installing software is a malicious binary.
