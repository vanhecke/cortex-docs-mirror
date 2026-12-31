# Slack application was installed
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: Slack Audit Log
DetMods: Identity Threat Module
Tags: Slack
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/slack-application-was-installed

## Description

A Slack application was installed by user.

## Attacker's goals

Adversaries may install Slack applications to obtain persistent OAuth bot tokens maintaining access to workspace messages and enabling spoofed internal communications.

## Investigative actions

Verify whether the application installation was authorized by the organization. Review the OAuth scopes granted to the application, particularly bot scopes that allow reading messages, sending messages, or accessing files. Investigate the user's recent activity for other suspicious actions.

## Variations (fields that differ from the rule above)

### Slack application was installed with suspicious characteristics
Sev: Low

**Description:**
A Slack application was installed by user with suspicious characteristics.

### A custom Slack application was installed
