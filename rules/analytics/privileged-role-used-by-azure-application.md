# Privileged role used by Azure application
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/privileged-role-used-by-azure-application

## Description

An Azure application with high-level API permissions invoked a request to the Microsoft Graph API.

## Attacker's goals

Leverage high-level permissions to gain persistence and access to sensitive information.

## Investigative actions

Check the application's role designation in the organization. Look for any unusual behavior originated from the suspected application.
