# A user took numerous screenshots
Sev: Informational
Tactic: Collection (TA0009)
Tech: Screen Capture (T1113); Data Staged: Local Data Staging (T1074.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-took-numerous-screenshots

## Description

A user took numerous screenshots. A valuable organization's information may have been collected in this way.

## Attacker's goals

Collect data and stage it on an endpoint in the organization.

## Investigative actions

Check whether this activity fits the user profile. Check for any other suspicious activity related to the host and the user involved in the alert. Check if there was a suspicious file upload following the massive screenshot activity. Check whether other users in the organization used the same process for file activity.
