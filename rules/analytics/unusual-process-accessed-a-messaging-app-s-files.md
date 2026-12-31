# Unusual process accessed a messaging app's files
Sev: Low
Tactic: Collection (TA0009); Reconnaissance (TA0043)
Tech: Data from Local System (T1005); Gather Victim Host Information (T1592)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Sensitive Information Stealing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-accessed-a-messaging-app-s-files

## Description

An unusual process has accessed files belonging to a messaging app.

## Attacker's goals

Obtain access to the user's message history and steal their contents.

## Investigative actions

Determine whether it is legitimate for the process to access such files. Analyze the process/application that accessed the file. Check for any other suspicious actions that were performed by the process. Look for unusual access of resources using credentials that may have been associated with the above messaging app.
