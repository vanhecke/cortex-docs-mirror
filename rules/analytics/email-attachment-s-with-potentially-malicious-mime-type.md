# Email attachment(s) with potentially malicious MIME type
Sev: Informational
Tactic: Stealth (TA0005); Execution (TA0002)
Tech: Masquerading: Masquerade File Type (T1036.008); User Execution (T1204)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/email-attachment-s-with-potentially-malicious-mime-type

## Description

The email message contains an attachment(s) with a potentially malicious MIME type.

## Attacker's goals

Bypass security filters and deliver malicious content to users Deploy malicious attachments through emails to compromise systems, gain unauthorized access, or facilitate cyber threats.

## Investigative actions

Carefully analyze attachments for any indications of suspicious or malicious behavior. Scrutinize the attachments for any suspicious indications. Confirm whether the attachments were successfully delivered to the recipient's mailbox. If the attachments were delivered successfully, verify whether the recipient downloaded them.

## Variations (fields that differ from the rule above)

### Attachment(s) with potentially malicious MIME type unusual for the organization

**Description:**
At least one attachment with a potentially malicious file mime-type was received in an email for the first time within the organization in the past 30 days.

### Attachment(s) with a potentially malicious MIME type that is unusual for the recipient

**Description:**
At least one attachment with a potentially malicious file mime-type was received in an email for the first time for the recipient in the past 30 days.
