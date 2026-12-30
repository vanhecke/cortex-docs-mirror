# Outbound email contains file-sharing service link sent to external recipient

ID: analytics/outbound-email-contains-file-sharing-service-link-sent-to-external-recipient
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Web Service: Exfiltration to Cloud Storage (T1567.002)
Tactics: Exfiltration (TA0010)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Exfiltration

Identifies outbound emails that include links to file-sharing services sent externally.

## Goal

Exfiltrate data by sharing a link to a file-sharing service with external recipients, bypassing attachment inspection and potentially evading visibility controls.

## Response

Review the shared URL to determine if the file is publicly accessible or shared outside the organization. Check if the file-sharing domain has been previously used by this sender or others in the organization. Investigate recent outbound emails for similar use of file-sharing services or unusual external recipients.

## Variation 1: Outbound email to external recipient(s) uses first-seen for organization file-sharing service

Name: Outbound email to external recipient(s) uses first-seen for organization file-sharing service

## Variation 2: Outbound email to external recipient(s) uses first-seen for sender file-sharing service

Name: Outbound email to external recipient(s) uses first-seen for sender file-sharing service
