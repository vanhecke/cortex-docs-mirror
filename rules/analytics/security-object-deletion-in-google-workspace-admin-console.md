# Security object deletion in Google Workspace Admin Console
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/security-object-deletion-in-google-workspace-admin-console

## Description

A security object was deleted in Google Workspace Admin Console.

## Attacker's goals

Adversaries may modify or disable security rules to avoid detection of their activities.

## Investigative actions

Investigate the security object name deleted and whether it was intended. Check if the user was recently granted new elevated permissions that allowed them to delete security rules. Follow other administrative or suspicious actions performed by this user around the same time.

## Variations (fields that differ from the rule above)

### Security object deletion in Google Workspace Admin Console for the first time
Sev: Low
