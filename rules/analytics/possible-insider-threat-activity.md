# Possible Insider Threat Activity

ID: analytics/possible-insider-threat-activity
Severity: Low
Type: analytics
MITRE: Financial Theft (T1657)
Tactics: Impact (TA0040)
Data sources: Azure Audit Log, AzureAD, AzureAD Audit Log, Microsoft Graph Logs, Office 365 Audit, Okta, Okta Audit Log, Palo Alto Networks Firewall EAL Logs, Palo Alto Networks Firewall threat Logs, Palo Alto Networks Global Protect, Third-Party VPNs, Slack Audit Log, XDR Agent, XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

A user was observed performing suspicious activity that might indicate an attempt to use their access to organizational resources for personal gain.

## Goal

An insider threat might use their access to organizational resources for personal gain.

## Response

Check how long the user has been part of the organization. Check if the user is about to leave the company. Verify that the user is not part of a department that performs such activity as part of daily operations.

## Variation 1: Indicate Insider Threat Activity

Name: Indicate Insider Threat Activity
Severity: Medium
