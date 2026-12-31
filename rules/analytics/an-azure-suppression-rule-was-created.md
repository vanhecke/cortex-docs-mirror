# An Azure Suppression Rule was created
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-suppression-rule-was-created

## Description

An Azure Suppression Rule was created.

## Attacker's goals

Bypass security measures.

## Investigative actions

Investigate the user's activity to determine the cause of the alert.
