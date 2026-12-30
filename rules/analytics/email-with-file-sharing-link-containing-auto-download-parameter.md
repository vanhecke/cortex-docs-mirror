# Email with file-sharing link containing auto-download parameter

ID: analytics/email-with-file-sharing-link-containing-auto-download-parameter
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Link (T1566.002), User Execution: Malicious File (T1204.002)
Tactics: Initial Access (TA0001), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

The email contains a link to a file-sharing service that includes parameters likely to trigger automatic download.

## Goal

The attacker may be attempting to deliver malware or exfiltrate data using auto-download file-sharing links.

## Response

Analyze the linked file(s) to determine if they pose any security risk. Check the sender's communication history within the organization. Analyze the file reputation using sandbox or threat intelligence sources. Verify whether similar links were sent to other users.

## Variation 1: External email with file-sharing link containing auto-download parameter

Name: External email with file-sharing link containing auto-download parameter
