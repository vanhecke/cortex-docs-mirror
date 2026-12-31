# Possible Insider Threat Activity
Sev: Low
Tactic: Impact (TA0040)
Tech: Financial Theft (T1657)
ReqData: Azure Audit Log; AzureAD; AzureAD Audit Log; Microsoft Graph Logs; Office 365 Audit; Okta; Okta Audit Log; Palo Alto Networks Firewall EAL Logs; Palo Alto Networks Firewall threat Logs; Palo Alto Networks Global Protect; Third-Party VPNs; Slack Audit Log; XDR Agent; XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-insider-threat-activity

## Description

A user was observed performing suspicious activity that might indicate an attempt to use their access to organizational resources for personal gain.

## Attacker's goals

An insider threat might use their access to organizational resources for personal gain.

## Investigative actions

Check how long the user has been part of the organization. Check if the user is about to leave the company. Verify that the user is not part of a department that performs such activity as part of daily operations.

## Variations (fields that differ from the rule above)

### Indicate Insider Threat Activity
Sev: Medium
