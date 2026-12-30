# Email attachment with a potentially malicious file extension

ID: analytics/email-attachment-with-a-potentially-malicious-file-extension
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566), User Execution (T1204)
Tactics: Initial Access (TA0001), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email

The email message includes attachments with file types that are typically blocked by the email vendor as a precaution due to their suspicious nature.

## Goal

Trick users into clicking on malicious attachments Deploy malicious attachments through emails to compromise systems, gain unauthorized access, or facilitate cyber threats.

## Response

Check the file types and investigate the legitimacy of files intended to be sent via email. Scrutinize the attachments for any suspicious indications. Confirm whether the attachments were successfully delivered to the recipient's mailbox. If the attachments were delivered successfully, verify whether the recipient downloaded them. Check the email address for any unusual spellings. Check the email address for any missing letters. Verify the sender's domain to confirm its legitimacy. Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before. Verify if the sender's IP address is identifiable.

## Variation 1: Attachment(s) with a potentially malicious file extension unusual for the organization

Name: Attachment(s) with a potentially malicious file extension unusual for the organization
Description: At least one attachment with a potentially malicious file extension was received in an email for the first time within the organization in the past 30 days.

## Variation 2: Attachment(s) with a potentially malicious file extension unusual for the recipient

Name: Attachment(s) with a potentially malicious file extension unusual for the recipient
Description: At least one attachment with a potentially malicious file extension was received in an email for the first time for the recipient in the past 30 days.
