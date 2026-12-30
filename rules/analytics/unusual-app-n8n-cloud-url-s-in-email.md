# Unusual app.n8n.cloud URL(s) in email

ID: analytics/unusual-app-n8n-cloud-url-s-in-email
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Link (T1566.002), User Execution (T1204)
Tactics: Initial Access (TA0001), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

The email contains unusual app.n8n.cloud URL(s) for the mailbox owner.

## Goal

Trick the user into interacting with a malicious n8n workflow automation link, potentially leading to credential harvesting, data exfiltration, or malware delivery.

## Response

Examine the n8n workflow URL to determine if it leads to a legitimate automation or a phishing page. Check the sender's communication history within the organization. Verify whether the mailbox owner or organization commonly uses n8n cloud workflows. Analyze whether similar n8n cloud links were sent to other users in the organization.

## Variation 1: Unusual app.n8n.cloud URL(s) in email for organization

Name: Unusual app.n8n.cloud URL(s) in email for organization
Severity: Low
Description: The email contains unusual app.n8n.cloud URL(s) for the organization.
