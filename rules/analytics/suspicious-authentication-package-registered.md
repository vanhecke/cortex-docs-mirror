# Suspicious authentication package registered
Sev: Medium
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution: Authentication Package (T1547.002)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 14 Days
src: analytics-alerts/alerts-by-name/suspicious-authentication-package-registered

## Description

The endpoint registered a suspicious authentication package, which may be used to gain persistence on the host by loading libraries into the time management service.

## Attacker's goals

Gain persistence using the legitimate Windows authentication package mechanism, which loads libraries into Windows services.

## Investigative actions

Verify if the registered library is malicious. Check if the installing software is a malicious binary. Check for any suspicious network activity from "lsass.exe".
