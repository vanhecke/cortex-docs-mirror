# Email marked as spam and bulk based on Spam Confidence Level and Bulk Complaint Level values
Sev: Informational
Tactic: Reconnaissance (TA0043); Initial Access (TA0001)
Tech: Phishing for Information (T1598); Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Spam
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/email-marked-as-spam-and-bulk-based-on-spam-confidence-level-and-bulk-complaint-level-values

## Description

The Spam Confidence Level (SCL) and Bulk Complaint Level (BCL) values, detected in the email's antispam headers, indicate that a message is more likely to be spam.

## Attacker's goals

Achieve financial gain, distribute malware, or phish for sensitive information through mass unsolicited emails.

## Investigative actions

Examine email headers to trace origins and check for signs of spoofing. Analyze the email content for spam indicators like suspicious links and aggressive marketing language. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Email with high Spam Confidence Level and Bulk Complaint Level values

### Email with high Spam Confidence Level or Bulk Complaint Level values

### Email with medium Spam Confidence Level and Bulk Complaint Level values

### Email with medium Spam Confidence Level or Bulk Complaint Level values
