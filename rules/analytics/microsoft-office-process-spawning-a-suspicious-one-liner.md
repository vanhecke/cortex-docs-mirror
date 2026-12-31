# Microsoft Office Process Spawning a Suspicious One-Liner
Sev: Low
Tactic: Execution (TA0002); Initial Access (TA0001)
Tech: User Execution (T1204); Phishing: Spearphishing Attachment (T1566.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-office-process-spawning-a-suspicious-one-liner

## Description

A Microsoft Office process spawned a commonly abused process with a full command (not a script), this is a typically malicious behavior.

## Attacker's goals

An attacker is trying to gain code execution on the host.

## Investigative actions

Check whether the command line executed is benign or normal for the host and/or user performing it. For example, employees working in finance may have legitimate use cases for complex Excel commands.
