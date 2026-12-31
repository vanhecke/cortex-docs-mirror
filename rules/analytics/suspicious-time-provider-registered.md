# Suspicious time provider registered
Sev: Medium
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution: Time Providers (T1547.003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-time-provider-registered

## Description

The endpoint time provider has been tampered, this change may be used to gain persistence on the host by loading libraries into the time management service.

## Attacker's goals

Gain persistence using the legitimate Windows time provider mechanism, which loads libraries into Windows services.

## Investigative actions

Verify if the registered library is malicious. Check if the software performing the installation is a malicious binary. Check for any network activity from a "svchost.exe -k LocalService" process that seems suspicious.

## Variations (fields that differ from the rule above)

### Suspicious time provider registered manually by reg.exe
Sev: High

### Suspicious time provider registered using an uncommon provider name
Sev: High
