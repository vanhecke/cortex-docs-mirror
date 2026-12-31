# MFA requirement in Slack was disabled
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Modify Authentication Process (T1556); Modify Authentication Process: Multi-Factor Authentication (T1556.006)
ReqData: Slack Audit Log
DetMods: Identity Threat Module
Tags: Slack
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mfa-requirement-in-slack-was-disabled

## Description

MFA requirement was disabled for email and password authentications in Slack, weakening the security posture of the organization.

## Attacker's goals

Adversaries may modify authentication process settings to weaken or disable multi-factor authentication controls, enabling unauthorized access to organizational resources.

## Investigative actions

Verify whether the MFA disablement was authorized and performed by a legitimate administrator. Determine if additional authentication policies were modified around the same time. Assess the impact of disabling MFA on the organization's security posture. Review the user's recent activity in Slack for other suspicious administrative actions. Correlate with sign-in events to verify the identity of the user performing the action.

## Variations (fields that differ from the rule above)

### MFA requirement in Slack was disabled with suspicious characteristics
Sev: Medium

**Description:**
MFA requirement was disabled for email and password authentications in Slack by a suspicious identity, weakening the security posture of the organization.
