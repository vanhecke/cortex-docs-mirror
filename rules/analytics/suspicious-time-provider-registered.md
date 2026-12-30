# Suspicious time provider registered

ID: analytics/suspicious-time-provider-registered
Severity: Medium
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Time Providers (T1547.003)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

The endpoint time provider has been tampered, this change may be used to gain persistence on the host by loading libraries into the time management service.

## Goal

Gain persistence using the legitimate Windows time provider mechanism, which loads libraries into Windows services.

## Response

Verify if the registered library is malicious. Check if the software performing the installation is a malicious binary. Check for any network activity from a "svchost.exe -k LocalService" process that seems suspicious.

## Variation 1: Suspicious time provider registered manually by reg.exe

Name: Suspicious time provider registered manually by reg.exe
Severity: High

## Variation 2: Suspicious time provider registered using an uncommon provider name

Name: Suspicious time provider registered using an uncommon provider name
Severity: High
