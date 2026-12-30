# Slack external communication policy was changed

ID: analytics/slack-external-communication-policy-was-changed
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Slack Audit Log
Modules: Identity Threat Module
Tags: Slack

A Slack Connect external communication policy setting was changed to a more permissive state. These settings control how the organization interacts with external entities through Slack Connect, including workflow usage, file sharing, direct message invitations, and channel management permissions.

## Goal

Adversaries may modify Slack Connect external communication policies to weaken organizational security boundaries, enabling unauthorized external access for data exfiltration, social engineering, or establishing covert communication channels with external entities.

## Response

Verify whether the Slack Connect policy change was authorized and performed by a legitimate administrator. Check if other Slack Connect settings were also modified around the same time. Review the user's recent activity in Slack for other suspicious administrative actions. Correlate with sign-in events to verify the identity of the user performing the action.

## Variation 1: Slack external communication policy was changed with suspicious characteristics

Name: Slack external communication policy was changed with suspicious characteristics
Severity: Low
Description: A Slack Connect external communication policy setting was changed to a more permissive state by a suspicious identity. These settings control how the organization interacts with external entities through Slack Connect, including workflow usage, file sharing, direct message invitations, and channel management permissions.
