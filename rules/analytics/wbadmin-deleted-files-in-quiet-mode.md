# Wbadmin deleted files in quiet mode

ID: analytics/wbadmin-deleted-files-in-quiet-mode
Severity: High
Type: analytics_bioc
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: XDR Agent

Wbadmin was used to delete files in quiet mode.

## Goal

Adversaries may delete the backup catalog to prevent recovery of a corrupted system.

## Response

Check if the delete action was legitimate and performed by an authorized user.
