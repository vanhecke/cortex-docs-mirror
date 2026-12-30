# Administrative Slack role was assigned to user

ID: analytics/administrative-slack-role-was-assigned-to-user
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Slack Audit Log
Modules: Identity Threat Module
Tags: Slack

An administrative Slack role was assigned to a user in the organization.

## Goal

Adversaries may assign administrative roles to compromised or attacker-controlled accounts to maintain persistent privileged access to the Slack organization.

## Response

Verify whether the role assignment was authorized and performed by a legitimate administrator. Review the actor's recent activity in Slack for other suspicious administrative actions. Check if the target user account was recently created or reactivated. Correlate with sign-in events to verify the identity of the user performing the action.

## Variation 1: Administrative Slack role was assigned to a non-admin user

Name: Administrative Slack role was assigned to a non-admin user
Severity: Low

## Variation 2: Administrative Slack role was assigned to user with suspicious characteristics

Name: Administrative Slack role was assigned to user with suspicious characteristics
Severity: Low
