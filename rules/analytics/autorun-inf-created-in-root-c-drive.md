# Autorun.inf created in root C drive
Sev: Medium
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Hijack Execution Flow: Services File Permissions Weakness (T1574.010); Replication Through Removable Media (T1091)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/autorun-inf-created-in-root-c-drive

## Description

An autorun file installed at the root of a C:\ drive is suspicious, as autorun files are typically associated with removable drives.

## Attacker's goals

The Autorun and AutoPlay components of Microsoft Windows operating systems may use 'Autorun.inf' to automatically execute a program (without user interaction). Adversaries can manipulate this mechanism to run a malicious program.

## Investigative actions

Read the content of the 'Autorun.inf' file from the root directory folder of the drive (the file may be hidden).
