# Unusual process accessed a macOS notes DB file

ID: analytics/unusual-process-accessed-a-macos-notes-db-file
Severity: Informational
Type: analytics_bioc
MITRE: Data from Information Repositories (T1213)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Sensitive Information Stealing Analytics

An unusual process has accessed a user's notes DB file.

## Goal

Obtain access to user's notes and steal their contents.

## Response

Determine whether it is legitimate for the process to access user's notes. Analyze the process/application that accessed the DB file. Check for any other suspicious actions that were performed by the process. Look for unusual access of resources using credentials that may be stored in the above notes.

## Variation 1: Unusual unsigned process accessed a macOS notes DB file

Name: Unusual unsigned process accessed a macOS notes DB file
Severity: Low
