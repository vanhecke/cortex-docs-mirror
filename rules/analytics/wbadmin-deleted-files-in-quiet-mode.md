# Wbadmin deleted files in quiet mode
Sev: High
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/wbadmin-deleted-files-in-quiet-mode

## Description

Wbadmin was used to delete files in quiet mode.

## Attacker's goals

Adversaries may delete the backup catalog to prevent recovery of a corrupted system.

## Investigative actions

Check if the delete action was legitimate and performed by an authorized user.
