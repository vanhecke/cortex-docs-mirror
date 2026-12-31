# Azure application removed
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hide Artifacts (T1564)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-application-removed

## Description

An Azure application has been deleted.

## Attacker's goals

Delete apps used for malicious activities.* Delete evidence of activity.

## Investigative actions

Check the Azure Portal for any changes in applications. Review the activities performed by the application.
