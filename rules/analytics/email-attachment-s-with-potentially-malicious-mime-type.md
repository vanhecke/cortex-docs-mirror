# Email attachment(s) with potentially malicious MIME type

ID: analytics/email-attachment-s-with-potentially-malicious-mime-type
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading: Masquerade File Type (T1036.008), User Execution (T1204)
Tactics: Stealth (TA0005), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email

The email message contains an attachment(s) with a potentially malicious MIME type.

## Goal

Bypass security filters and deliver malicious content to users Deploy malicious attachments through emails to compromise systems, gain unauthorized access, or facilitate cyber threats.

## Response

Carefully analyze attachments for any indications of suspicious or malicious behavior. Scrutinize the attachments for any suspicious indications. Confirm whether the attachments were successfully delivered to the recipient's mailbox. If the attachments were delivered successfully, verify whether the recipient downloaded them.

## Variation 1: Attachment(s) with potentially malicious MIME type unusual for the organization

Name: Attachment(s) with potentially malicious MIME type unusual for the organization
Description: At least one attachment with a potentially malicious file mime-type was received in an email for the first time within the organization in the past 30 days.

## Variation 2: Attachment(s) with a potentially malicious MIME type that is unusual for the recipient

Name: Attachment(s) with a potentially malicious MIME type that is unusual for the recipient
Description: At least one attachment with a potentially malicious file mime-type was received in an email for the first time for the recipient in the past 30 days.
