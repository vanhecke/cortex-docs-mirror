# Uncommon AT task-job creation by user

ID: analytics/uncommon-at-task-job-creation-by-user
Severity: Low
Type: analytics_bioc
MITRE: Scheduled Task/Job: At (T1053.002)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An unpopular AT task-job was created by a user.

## Goal

Attackers may use at task-jobs for persistence or executing malicious files.

## Response

Check the AT job task for suspicious activity.

## Variation 1: Uncommon AT task-job creation by user from a web server process

Name: Uncommon AT task-job creation by user from a web server process
Severity: Medium
Description: A web process used the AT command to create a new AT task-job.

## Variation 2: Uncommon AT task-job creation by user from unpopular process

Name: Uncommon AT task-job creation by user from unpopular process
Description: An unpopular process created an AT task-job on the host, which is not popular in the organization.
