# Azure application consent

ID: analytics/azure-application-consent
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566), Phishing: Spearphishing Link (T1566.002), Steal Application Access Token (T1528), Trusted Relationship (T1199)
Tactics: Initial Access (TA0001), Credential Access (TA0006)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics

An identity consented permissions to an application.

## Goal

Get access to credentials, data or an organization via applications with sufficient permissions.

## Response

Follow further actions by the consenting user. Check for new resource creations by the new user. Check how the consenting user got to the application. Verify the application creators. Check what permissions the application requested. Check for possible phishing in the organization.

## Variation 1: First seen Azure admin consent to an application

Name: First seen Azure admin consent to an application
Severity: Low
Description: An administrative identity consented permissions to an application.
