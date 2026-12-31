# Outbound email contains file-sharing service link sent to external recipient
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Web Service: Exfiltration to Cloud Storage (T1567.002)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/outbound-email-contains-file-sharing-service-link-sent-to-external-recipient

## Description

Identifies outbound emails that include links to file-sharing services sent externally.

## Attacker's goals

Exfiltrate data by sharing a link to a file-sharing service with external recipients, bypassing attachment inspection and potentially evading visibility controls.

## Investigative actions

Review the shared URL to determine if the file is publicly accessible or shared outside the organization. Check if the file-sharing domain has been previously used by this sender or others in the organization. Investigate recent outbound emails for similar use of file-sharing services or unusual external recipients.

## Variations (fields that differ from the rule above)

### Outbound email to external recipient(s) uses first-seen for organization file-sharing service

### Outbound email to external recipient(s) uses first-seen for sender file-sharing service
