# Email attachment with a potentially malicious file extension
Sev: Informational
Tactic: Initial Access (TA0001); Execution (TA0002)
Tech: Phishing (T1566); User Execution (T1204)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/email-attachment-with-a-potentially-malicious-file-extension

## Description

The email message includes attachments with file types that are typically blocked by the email vendor as a precaution due to their suspicious nature.

## Attacker's goals

Trick users into clicking on malicious attachments Deploy malicious attachments through emails to compromise systems, gain unauthorized access, or facilitate cyber threats.

## Investigative actions

Check the file types and investigate the legitimacy of files intended to be sent via email. Scrutinize the attachments for any suspicious indications. Confirm whether the attachments were successfully delivered to the recipient's mailbox. If the attachments were delivered successfully, verify whether the recipient downloaded them. Check the email address for any unusual spellings. Check the email address for any missing letters. Verify the sender's domain to confirm its legitimacy. Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before. Verify if the sender's IP address is identifiable.

## Variations (fields that differ from the rule above)

### Attachment(s) with a potentially malicious file extension unusual for the organization

**Description:**
At least one attachment with a potentially malicious file extension was received in an email for the first time within the organization in the past 30 days.

### Attachment(s) with a potentially malicious file extension unusual for the recipient

**Description:**
At least one attachment with a potentially malicious file extension was received in an email for the first time for the recipient in the past 30 days.
