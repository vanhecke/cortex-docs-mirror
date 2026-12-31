# GCP VPC Firewall Rule Deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/gcp-vpc-firewall-rule-deletion

## Description

A GCP VPC firewall rule was deleted. An attacker might use this technique to access restricted resources.

## Attacker's goals

Access restricted resources.

## Investigative actions

Check if there were any network attempts that fit the deleted rule. Check The cloud identity activity prior/after to the rule deletion.
