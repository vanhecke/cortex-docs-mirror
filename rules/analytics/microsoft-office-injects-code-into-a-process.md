# Microsoft Office injects code into a process

ID: analytics/microsoft-office-injects-code-into-a-process
Severity: Low
Type: analytics_bioc
MITRE: Phishing: Spearphishing Attachment (T1566.001), Process Injection (T1055)
Tactics: Initial Access (TA0001), Stealth (TA0005)
Data sources: XDR Agent
Tags: Injection Analytics

An attacker may inject payloads into processes via Microsoft Office. While legitimate in certain cases, code injection can also be used in malicious ways.

## Goal

An attacker attempts to gain code execution via a phishing document. Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Response

Check the source of the document (received by mail or loaded locally). Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Unsigned Microsoft Office injects code into a process

Name: Unsigned Microsoft Office injects code into a process
Severity: High
MITRE: Phishing: Spearphishing Attachment (T1566.001), Process Injection (T1055), Masquerading: Match Legitimate Resource Name or Location (T1036.005)

## Variation 2: Microsoft Office injects code into a process to a non-standard PE section

Name: Microsoft Office injects code into a process to a non-standard PE section
Severity: High

## Variation 3: Microsoft Office injects code into a process to an undeclared memory page

Name: Microsoft Office injects code into a process to an undeclared memory page
Severity: Medium

## Variation 4: Microsoft Office injects code into a process from an unsigned process

Name: Microsoft Office injects code into a process from an unsigned process
Severity: Medium

## Variation 5: Microsoft Office macro-enabled spreadsheet (XLSM) injects code into a process

Name: Microsoft Office macro-enabled spreadsheet (XLSM) injects code into a process
Severity: Medium
