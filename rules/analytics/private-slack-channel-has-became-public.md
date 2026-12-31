# Private Slack channel has became public
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories (T1213)
ReqData: Slack Audit Log
DetMods: Identity Threat Module
Tags: Slack
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/private-slack-channel-has-became-public

## Description

A private Slack channel was converted to now be public.

## Attacker's goals

Adversaries may convert private channels to public to expose sensitive communications or share critical discussions with external organizations.

## Investigative actions

Verify whether the channel conversion was authorized and performed by a legitimate administrator. Review the channel's content and membership to assess the impact of making it public. Review the actor user's recent activity in Slack for suspicious administrative actions. Correlate with sign-in events to verify the identity of the user performing the action.

## Variations (fields that differ from the rule above)

### Private Slack channel has became public on a Slack Connect channel
Sev: Low

**Description:**
A private Slack Connect channel was converted to public. Slack Connect channels are shared with external organizations.

### Private Slack channel has became public with suspicious characteristics
Sev: Low
