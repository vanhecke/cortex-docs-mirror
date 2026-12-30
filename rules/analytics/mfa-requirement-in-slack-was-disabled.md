# MFA requirement in Slack was disabled

ID: analytics/mfa-requirement-in-slack-was-disabled
Severity: Low
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556), Modify Authentication Process: Multi-Factor Authentication (T1556.006)
Tactics: Defense Impairment (TA0112)
Data sources: Slack Audit Log
Modules: Identity Threat Module
Tags: Slack

MFA requirement was disabled for email and password authentications in Slack, weakening the security posture of the organization.

## Goal

Adversaries may modify authentication process settings to weaken or disable multi-factor authentication controls, enabling unauthorized access to organizational resources.

## Response

Verify whether the MFA disablement was authorized and performed by a legitimate administrator. Determine if additional authentication policies were modified around the same time. Assess the impact of disabling MFA on the organization's security posture. Review the user's recent activity in Slack for other suspicious administrative actions. Correlate with sign-in events to verify the identity of the user performing the action.

## Variation 1: MFA requirement in Slack was disabled with suspicious characteristics

Name: MFA requirement in Slack was disabled with suspicious characteristics
Severity: Medium
Description: MFA requirement was disabled for email and password authentications in Slack by a suspicious identity, weakening the security posture of the organization.
