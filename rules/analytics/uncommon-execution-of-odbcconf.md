# Uncommon execution of ODBCConf

ID: analytics/uncommon-execution-of-odbcconf
Severity: Low
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Odbcconf (T1218.008)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Attackers may abuse the Odbcconf.exe Windows utility to proxy the execution of malicious DLL files.

## Goal

Execute arbitrary code or load malicious DLL modules undetected within Microsoft signed program from Microsoft signed process.

## Response

Check the execution command-line, in case of 'REGSVR' points to a DLL, then check it. If the command-line contains '/f' argument (for script file) check the content of the script.

## Variation 1: Uncommon execution of ODBCConf to load dll directly

Name: Uncommon execution of ODBCConf to load dll directly
Severity: High
