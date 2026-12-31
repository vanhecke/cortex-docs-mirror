# Suspicious print processor registered
Sev: Medium
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution: Print Processors (T1547.012)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-print-processor-registered

## Description

The endpoint registered a new print processor, which may be used to gain persistence on the host by loading libraries into the time management service.

## Attacker's goals

Gain persistence using the legitimate windows print processor mechanism, which loads libraries into Windows services.

## Investigative actions

Verify if the registered library is malicious. Check if the installing software is a malicious binary. Check for any suspicious network activity from svchost.exe or spoolsv.exe.
