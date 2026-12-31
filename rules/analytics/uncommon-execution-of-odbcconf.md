# Uncommon execution of ODBCConf
Sev: Low
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Odbcconf (T1218.008)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-execution-of-odbcconf

## Description

Attackers may abuse the Odbcconf.exe Windows utility to proxy the execution of malicious DLL files.

## Attacker's goals

Execute arbitrary code or load malicious DLL modules undetected within Microsoft signed program from Microsoft signed process.

## Investigative actions

Check the execution command-line, in case of 'REGSVR' points to a DLL, then check it. If the command-line contains '/f' argument (for script file) check the content of the script.

## Variations (fields that differ from the rule above)

### Uncommon execution of ODBCConf to load dll directly
Sev: High
