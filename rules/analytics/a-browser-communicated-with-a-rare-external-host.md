# A browser communicated with a rare external host

ID: analytics/a-browser-communicated-with-a-rare-external-host
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: Abnormal Communication Analytics, ClickFix Analytics

A browser process connected to an external host that is rarely accessed within the organization. This pattern can indicate a user being redirected to an attacker-controlled site, such as the landing page of a ClickFix or malvertising lure.

## Goal

Redirect the user to an attacker-controlled landing page to deliver a social-engineering lure or payload.

## Response

Identify the browser and the destination host, and determine whether the traffic is malicious. Look for other endpoints on your network that are also contacting the destination host. Inspect the host or URL for suspicious indicators or its presence in malicious reputation lists. Check whether a terminal command (e.g. a curl one-liner) followed shortly after, which would indicate a ClickFix paste.

## Variation 1: A browser communicated with a rare external host involving a known advertising click domain

Name: A browser communicated with a rare external host involving a known advertising click domain
Description: A browser process connected to an external host that is rarely accessed within the organization. This pattern can indicate a user being redirected to an attacker-controlled site, such as the landing page of a ClickFix or malvertising lure, where the host is a known advertising click domain reached through a sponsored ad click.
MITRE: Application Layer Protocol (T1071), User Execution (T1204), User Execution: Malicious Link (T1204.001)
Tactics: Command and Control (TA0011), Execution (TA0002)
