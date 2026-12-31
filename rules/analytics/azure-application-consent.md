# Azure application consent
Sev: Informational
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Phishing (T1566); Phishing: Spearphishing Link (T1566.002); Steal Application Access Token (T1528); Trusted Relationship (T1199)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-application-consent

## Description

An identity consented permissions to an application.

## Attacker's goals

Get access to credentials, data or an organization via applications with sufficient permissions.

## Investigative actions

Follow further actions by the consenting user. Check for new resource creations by the new user. Check how the consenting user got to the application. Verify the application creators. Check what permissions the application requested. Check for possible phishing in the organization.

## Variations (fields that differ from the rule above)

### First seen Azure admin consent to an application
Sev: Low

**Description:**
An administrative identity consented permissions to an application.
