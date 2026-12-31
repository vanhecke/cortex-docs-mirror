# GCP Firewall Rule creation
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/gcp-firewall-rule-creation

## Description

A GCP VPN firewall rule was created. An attacker might use this technique to block or open access to/from restricted areas.

## Attacker's goals

Access restricted resources.

## Investigative actions

Check if there were any network attempts that fit the created rule. Check the cloud identity activity before and after the rule creation.
