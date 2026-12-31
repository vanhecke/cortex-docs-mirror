# Slack external communication policy was changed
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Slack Audit Log
DetMods: Identity Threat Module
Tags: Slack
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/slack-external-communication-policy-was-changed

## Description

A Slack Connect external communication policy setting was changed to a more permissive state. These settings control how the organization interacts with external entities through Slack Connect, including workflow usage, file sharing, direct message invitations, and channel management permissions.

## Attacker's goals

Adversaries may modify Slack Connect external communication policies to weaken organizational security boundaries, enabling unauthorized external access for data exfiltration, social engineering, or establishing covert communication channels with external entities.

## Investigative actions

Verify whether the Slack Connect policy change was authorized and performed by a legitimate administrator. Check if other Slack Connect settings were also modified around the same time. Review the user's recent activity in Slack for other suspicious administrative actions. Correlate with sign-in events to verify the identity of the user performing the action.

## Variations (fields that differ from the rule above)

### Slack external communication policy was changed with suspicious characteristics
Sev: Low

**Description:**
A Slack Connect external communication policy setting was changed to a more permissive state by a suspicious identity. These settings control how the organization interacts with external entities through Slack Connect, including workflow usage, file sharing, direct message invitations, and channel management permissions.
