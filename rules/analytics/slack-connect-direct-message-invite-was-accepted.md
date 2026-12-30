# Slack Connect direct message invite was accepted

ID: analytics/slack-connect-direct-message-invite-was-accepted
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Slack Audit Log
Modules: Identity Threat Module
Tags: Slack

A user in the organization accepted a Slack Connect direct message invite from external user.

## Goal

Attackers may leverage Slack Connect direct message invites to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Response

Verify whether the external organization and user are known and authorized to communicate with users in the organization. Review the content of the direct message conversation for phishing indicators. Check the external user's email domain reputation. Review past Slack Connect activity from the same external organization. Follow further actions performed by the internal user's account after accepting the invite.

## Variation 1: Slack Connect direct message invite was accepted from a suspicious external user

Name: Slack Connect direct message invite was accepted from a suspicious external user
Severity: Low
Description: A user in the organization accepted a Slack Connect direct message invite from an external user with a suspicious email address.

## Variation 2: Abnormal Slack Connect direct message invite was accepted

Name: Abnormal Slack Connect direct message invite was accepted
Severity: Low
Description: A user in the organization accepted a Slack Connect direct message invite from an external organization that was not seen in the last 30 days.
