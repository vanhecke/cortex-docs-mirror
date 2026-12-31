# A browser communicated with a rare external host
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: XDR Agent
Tags: Abnormal Communication Analytics, ClickFix Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-browser-communicated-with-a-rare-external-host

## Description

A browser process connected to an external host that is rarely accessed within the organization. This pattern can indicate a user being redirected to an attacker-controlled site, such as the landing page of a ClickFix or malvertising lure.

## Attacker's goals

Redirect the user to an attacker-controlled landing page to deliver a social-engineering lure or payload.

## Investigative actions

Identify the browser and the destination host, and determine whether the traffic is malicious. Look for other endpoints on your network that are also contacting the destination host. Inspect the host or URL for suspicious indicators or its presence in malicious reputation lists. Check whether a terminal command (e.g. a curl one-liner) followed shortly after, which would indicate a ClickFix paste.

## Variations (fields that differ from the rule above)

### A browser communicated with a rare external host involving a known advertising click domain
Tactic: Command and Control (TA0011); Execution (TA0002)
Tech: Application Layer Protocol (T1071); User Execution (T1204); User Execution: Malicious Link (T1204.001)

**Description:**
A browser process connected to an external host that is rarely accessed within the organization. This pattern can indicate a user being redirected to an attacker-controlled site, such as the landing page of a ClickFix or malvertising lure, where the host is a known advertising click domain reached through a sponsored ad click.
