# Rare Unsigned Process Spawned by Office Process Under Suspicious Directory
Sev: Low
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-unsigned-process-spawned-by-office-process-under-suspicious-directory

## Description

Microsoft Office executed an unsigned process in a suspicious directory. This behavior is common with malicious macros.

## Attacker's goals

Attackers execute commands after infiltrating by using phishing or exploiting a vulnerability in an office.

## Investigative actions

Investigate the executed process. Investigate the document/email that initiated it.
