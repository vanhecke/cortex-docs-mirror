# Unusual process accessed a web browser history file
Sev: Low
Tactic: Discovery (TA0007); Collection (TA0009)
Tech: Browser Information Discovery (T1217); Data from Local System (T1005); Automated Collection (T1119)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Sensitive Information Stealing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-accessed-a-web-browser-history-file

## Description

An unusual process has accessed a web browser history file.

## Attacker's goals

Obtain access to the user's browsing history and steal their contents.

## Investigative actions

Determine whether it is legitimate for the process to access web browser history. Analyze the process/application that accessed the file. Check for any other suspicious actions that were performed by the process. Look for unusual access of resources using credentials that may be stored in the above file.

## Variations (fields that differ from the rule above)

### Unusual process accessed a web browser history file on Linux
