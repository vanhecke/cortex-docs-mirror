# A Google Workspace user was added to a group
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-google-workspace-user-was-added-to-a-group

## Description

A user added another user to a Google Workspace group.

## Attacker's goals

Adversaries may manipulate accounts and groups to maintain access to victim systems.

## Investigative actions

Check if the identity intended to perform this action, or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the user was added to a sensitive group. Follow further actions done by the account.
