# Administrative Slack role was assigned to user
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: Slack Audit Log
DetMods: Identity Threat Module
Tags: Slack
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/administrative-slack-role-was-assigned-to-user

## Description

An administrative Slack role was assigned to a user in the organization.

## Attacker's goals

Adversaries may assign administrative roles to compromised or attacker-controlled accounts to maintain persistent privileged access to the Slack organization.

## Investigative actions

Verify whether the role assignment was authorized and performed by a legitimate administrator. Review the actor's recent activity in Slack for other suspicious administrative actions. Check if the target user account was recently created or reactivated. Correlate with sign-in events to verify the identity of the user performing the action.

## Variations (fields that differ from the rule above)

### Administrative Slack role was assigned to a non-admin user
Sev: Low

### Administrative Slack role was assigned to user with suspicious characteristics
Sev: Low
