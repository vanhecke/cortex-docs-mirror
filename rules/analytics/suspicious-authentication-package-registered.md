# Suspicious authentication package registered

ID: analytics/suspicious-authentication-package-registered
Severity: Medium
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Authentication Package (T1547.002)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

The endpoint registered a suspicious authentication package, which may be used to gain persistence on the host by loading libraries into the time management service.

## Goal

Gain persistence using the legitimate Windows authentication package mechanism, which loads libraries into Windows services.

## Response

Verify if the registered library is malicious. Check if the installing software is a malicious binary. Check for any suspicious network activity from "lsass.exe".
