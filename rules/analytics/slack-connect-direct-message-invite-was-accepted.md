# Slack Connect direct message invite was accepted
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Slack Audit Log
DetMods: Identity Threat Module
Tags: Slack
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/slack-connect-direct-message-invite-was-accepted

## Description

A user in the organization accepted a Slack Connect direct message invite from external user.

## Attacker's goals

Attackers may leverage Slack Connect direct message invites to conduct phishing attacks by exploiting trusted communication channels with users inside the organization.

## Investigative actions

Verify whether the external organization and user are known and authorized to communicate with users in the organization. Review the content of the direct message conversation for phishing indicators. Check the external user's email domain reputation. Review past Slack Connect activity from the same external organization. Follow further actions performed by the internal user's account after accepting the invite.

## Variations (fields that differ from the rule above)

### Slack Connect direct message invite was accepted from a suspicious external user
Sev: Low

**Description:**
A user in the organization accepted a Slack Connect direct message invite from an external user with a suspicious email address.

### Abnormal Slack Connect direct message invite was accepted
Sev: Low

**Description:**
A user in the organization accepted a Slack Connect direct message invite from an external organization that was not seen in the last 30 days.
