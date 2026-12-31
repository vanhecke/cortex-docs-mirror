# Suspicious Process Spawned by Adobe Reader
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Phishing: Spearphishing Attachment (T1566.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-process-spawned-by-adobe-reader

## Description

Unusual process spawned by Adobe Reader with an uncommon command line.

## Attacker's goals

An attacker attempts to gain code execution via a phishing document.

## Investigative actions

Check the source of the document (received by mail or loaded locally). Investigate the child processes for malicious activity and network connections to an external host.
