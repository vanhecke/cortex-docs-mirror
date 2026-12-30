# Private Slack channel has became public

ID: analytics/private-slack-channel-has-became-public
Severity: Informational
Type: analytics_bioc
MITRE: Data from Information Repositories (T1213)
Tactics: Collection (TA0009)
Data sources: Slack Audit Log
Modules: Identity Threat Module
Tags: Slack

A private Slack channel was converted to now be public.

## Goal

Adversaries may convert private channels to public to expose sensitive communications or share critical discussions with external organizations.

## Response

Verify whether the channel conversion was authorized and performed by a legitimate administrator. Review the channel's content and membership to assess the impact of making it public. Review the actor user's recent activity in Slack for suspicious administrative actions. Correlate with sign-in events to verify the identity of the user performing the action.

## Variation 1: Private Slack channel has became public on a Slack Connect channel

Name: Private Slack channel has became public on a Slack Connect channel
Severity: Low
Description: A private Slack Connect channel was converted to public. Slack Connect channels are shared with external organizations.

## Variation 2: Private Slack channel has became public with suspicious characteristics

Name: Private Slack channel has became public with suspicious characteristics
Severity: Low
