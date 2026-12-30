# Suspicious print processor registered

ID: analytics/suspicious-print-processor-registered
Severity: Medium
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Print Processors (T1547.012)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

The endpoint registered a new print processor, which may be used to gain persistence on the host by loading libraries into the time management service.

## Goal

Gain persistence using the legitimate windows print processor mechanism, which loads libraries into Windows services.

## Response

Verify if the registered library is malicious. Check if the installing software is a malicious binary. Check for any suspicious network activity from svchost.exe or spoolsv.exe.
