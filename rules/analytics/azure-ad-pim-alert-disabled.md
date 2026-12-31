# Azure AD PIM alert disabled
Sev: Medium
Tactic: Defense Impairment (TA0112)
Tech: Domain or Tenant Policy Modification (T1484)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-ad-pim-alert-disabled

## Description

An identity disabled an Azure AD PIM alert.

## Attacker's goals

An attacker might want to disable alerts associated with authentication requirements for privileged access. This may allow malicious activities to go unnoticed.

## Investigative actions

Check what alert was disabled. Check whether the user that disabled the alert is permitted to perform such actions.
