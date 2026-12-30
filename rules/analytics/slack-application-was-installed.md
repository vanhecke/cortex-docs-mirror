# Slack application was installed

ID: analytics/slack-application-was-installed
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: Slack Audit Log
Modules: Identity Threat Module
Tags: Slack

A Slack application was installed by user.

## Goal

Adversaries may install Slack applications to obtain persistent OAuth bot tokens maintaining access to workspace messages and enabling spoofed internal communications.

## Response

Verify whether the application installation was authorized by the organization. Review the OAuth scopes granted to the application, particularly bot scopes that allow reading messages, sending messages, or accessing files. Investigate the user's recent activity for other suspicious actions.

## Variation 1: Slack application was installed with suspicious characteristics

Name: Slack application was installed with suspicious characteristics
Severity: Low
Description: A Slack application was installed by user with suspicious characteristics.

## Variation 2: A custom Slack application was installed

Name: A custom Slack application was installed
