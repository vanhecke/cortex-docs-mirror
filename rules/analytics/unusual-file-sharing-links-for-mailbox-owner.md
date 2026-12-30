# Unusual file-sharing links for mailbox owner

ID: analytics/unusual-file-sharing-links-for-mailbox-owner
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Link (T1566.002), User Execution: Malicious File (T1204.002)
Tactics: Initial Access (TA0001), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

The email contains unusual file-sharing link(s) for mailbox owner.

## Goal

Deliver malware or exfiltrate data via auto-download file-sharing links.

## Response

Analyze the linked file(s) to determine if they pose any security risk. Check the sender's communication history within the organization. Analyze the file reputation using sandbox or threat intelligence sources. Verify whether similar links were sent to other users.

## Variation 1: Unusual file-sharing links for organization

Name: Unusual file-sharing links for organization
Description: The email contains unusual file-sharing link(s) for organization.
