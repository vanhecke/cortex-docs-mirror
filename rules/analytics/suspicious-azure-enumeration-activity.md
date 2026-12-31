# Suspicious Azure enumeration activity
Sev: Medium
Tactic: Discovery (TA0007)
Tech: Cloud Service Discovery (T1526)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-azure-enumeration-activity

## Description

An Azure identity performed resource enumeration across multiple services using Microsoft Graph.

## Attacker's goals

Map the Azure tenant and detect potential resources to abuse.

## Investigative actions

Check the identity's role designation in the organization. Identify which resources were discovered. Investigate if the discovered resources were used to extract sensitive information or perform other attacks in the cloud environment.
