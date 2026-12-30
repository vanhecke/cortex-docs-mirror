# Azure Privilege Escalation Using an Application

ID: analytics/azure-privilege-escalation-using-an-application
Severity: Medium
Type: analytics
MITRE: Abuse Elevation Control Mechanism (T1548)
Tactics: Privilege Escalation (TA0004)
Data sources: Azure Audit Log, AzureAD, AzureAD Audit Log, Microsoft Graph Logs, Office 365 Audit, Okta, Okta Audit Log, Palo Alto Networks Firewall EAL Logs, Palo Alto Networks Firewall threat Logs, Palo Alto Networks Global Protect, Third-Party VPNs, Slack Audit Log, XDR Agent, XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Threat Module

An Azure application was observed assigning an Azure administrator role to a user. This might indicate a privilege escalation attempt.

## Goal

An attacker may add additional roles or permissions to an attacker controlled cloud account to maintain persistent access to a tenant.

## Response

Check if the affected account is new to the organization. Check whether the application that added the account to the role is permitted to perform such actions. Check what can be affected by the assigned role* Follow further actions done by the account that was added to the role.
