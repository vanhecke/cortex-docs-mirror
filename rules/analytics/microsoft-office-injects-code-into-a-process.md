# Microsoft Office injects code into a process
Sev: Low
Tactic: Initial Access (TA0001); Stealth (TA0005)
Tech: Phishing: Spearphishing Attachment (T1566.001); Process Injection (T1055)
ReqData: XDR Agent
Tags: Injection Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-office-injects-code-into-a-process

## Description

An attacker may inject payloads into processes via Microsoft Office. While legitimate in certain cases, code injection can also be used in malicious ways.

## Attacker's goals

An attacker attempts to gain code execution via a phishing document. Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Investigative actions

Check the source of the document (received by mail or loaded locally). Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Unsigned Microsoft Office injects code into a process
Sev: High
Tech: Phishing: Spearphishing Attachment (T1566.001); Process Injection (T1055); Masquerading: Match Legitimate Resource Name or Location (T1036.005)

### Microsoft Office injects code into a process to a non-standard PE section
Sev: High

### Microsoft Office injects code into a process to an undeclared memory page
Sev: Medium

### Microsoft Office injects code into a process from an unsigned process
Sev: Medium

### Microsoft Office macro-enabled spreadsheet (XLSM) injects code into a process
Sev: Medium
