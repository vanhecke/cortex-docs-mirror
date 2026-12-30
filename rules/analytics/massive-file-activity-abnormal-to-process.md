# Massive file activity abnormal to process

ID: analytics/massive-file-activity-abnormal-to-process
Severity: Informational
Type: analytics
MITRE: Automated Collection (T1119), Data Staged: Local Data Staging (T1074.001)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module
Tags: Data Detection & Response

A user generated massive file activity by size or distinct file count.

## Goal

Collect data and stage it on an endpoint in the organization.

## Response

Check whether the process that created the massive file activity creates network connections as well. Check which files the process performed the activity on. Check whether other users in the organization used the same process for file activity.

## Variation 1: Massive file activity over 500 MB abnormal to process

Name: Massive file activity over 500 MB abnormal to process
Severity: Low
