# A user performed suspiciously massive file activity
Sev: Informational
Tactic: Collection (TA0009)
Tech: Automated Collection (T1119); Data Staged: Local Data Staging (T1074.001); Data Staged: Remote Data Staging (T1074.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
Tags: Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-performed-suspiciously-massive-file-activity

## Description

A user generated massive file activity by size or distinct file count.

## Attacker's goals

Collect data and stage it on an endpoint in the organization.

## Investigative actions

Check whether the process that created the massive file activity creates network connections as well. Check which files the process performed the activity on. Check whether other users in the organization used the same process for file activity.

## Variations (fields that differ from the rule above)

### A user performed suspiciously large file activities over 1 GB in a short period of time
Sev: Low
