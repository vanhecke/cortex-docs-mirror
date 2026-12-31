# Uncommon AT task-job creation by user
Sev: Low
Tactic: Persistence (TA0003)
Tech: Scheduled Task/Job: At (T1053.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-at-task-job-creation-by-user

## Description

An unpopular AT task-job was created by a user.

## Attacker's goals

Attackers may use at task-jobs for persistence or executing malicious files.

## Investigative actions

Check the AT job task for suspicious activity.

## Variations (fields that differ from the rule above)

### Uncommon AT task-job creation by user from a web server process
Sev: Medium

**Description:**
A web process used the AT command to create a new AT task-job.

### Uncommon AT task-job creation by user from unpopular process

**Description:**
An unpopular process created an AT task-job on the host, which is not popular in the organization.
