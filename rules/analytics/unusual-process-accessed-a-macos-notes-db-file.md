# Unusual process accessed a macOS notes DB file
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories (T1213)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Sensitive Information Stealing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-accessed-a-macos-notes-db-file

## Description

An unusual process has accessed a user's notes DB file.

## Attacker's goals

Obtain access to user's notes and steal their contents.

## Investigative actions

Determine whether it is legitimate for the process to access user's notes. Analyze the process/application that accessed the DB file. Check for any other suspicious actions that were performed by the process. Look for unusual access of resources using credentials that may be stored in the above notes.

## Variations (fields that differ from the rule above)

### Unusual unsigned process accessed a macOS notes DB file
Sev: Low
