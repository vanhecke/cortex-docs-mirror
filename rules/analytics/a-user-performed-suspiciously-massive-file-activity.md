# A user performed suspiciously massive file activity

ID: analytics/a-user-performed-suspiciously-massive-file-activity
Severity: Informational
Type: analytics
MITRE: Automated Collection (T1119), Data Staged: Local Data Staging (T1074.001), Data Staged: Remote Data Staging (T1074.002)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module
Tags: Data Detection & Response

A user generated massive file activity by size or distinct file count.

## Goal

Collect data and stage it on an endpoint in the organization.

## Response

Check whether the process that created the massive file activity creates network connections as well. Check which files the process performed the activity on. Check whether other users in the organization used the same process for file activity.

## Variation 1: A user performed suspiciously large file activities over 1 GB in a short period of time

Name: A user performed suspiciously large file activities over 1 GB in a short period of time
Severity: Low
