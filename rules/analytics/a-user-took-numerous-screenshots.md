# A user took numerous screenshots

ID: analytics/a-user-took-numerous-screenshots
Severity: Informational
Type: analytics
MITRE: Screen Capture (T1113), Data Staged: Local Data Staging (T1074.001)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

A user took numerous screenshots. A valuable organization's information may have been collected in this way.

## Goal

Collect data and stage it on an endpoint in the organization.

## Response

Check whether this activity fits the user profile. Check for any other suspicious activity related to the host and the user involved in the alert. Check if there was a suspicious file upload following the massive screenshot activity. Check whether other users in the organization used the same process for file activity.
