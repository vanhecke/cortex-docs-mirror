# Autorun.inf created in root C drive

ID: analytics/autorun-inf-created-in-root-c-drive
Severity: Medium
Type: analytics_bioc
MITRE: Hijack Execution Flow: Services File Permissions Weakness (T1574.010), Replication Through Removable Media (T1091)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: XDR Agent

An autorun file installed at the root of a C:\ drive is suspicious, as autorun files are typically associated with removable drives.

## Goal

The Autorun and AutoPlay components of Microsoft Windows operating systems may use 'Autorun.inf' to automatically execute a program (without user interaction). Adversaries can manipulate this mechanism to run a malicious program.

## Response

Read the content of the 'Autorun.inf' file from the root directory folder of the drive (the file may be hidden).
