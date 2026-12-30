# Usage of homograph characters detected in an email attachment(s) name

ID: analytics/usage-of-homograph-characters-detected-in-an-email-attachment-s-name
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Attachment (T1566.001), Masquerading (T1036)
Tactics: Initial Access (TA0001), Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Evasion, Phishing

Detected characters resembling Latin letters within an email attachment(s) name. This method could be used as a method to evade text or file scanners and analyzers.

## Goal

Evade file scanner defenses, tricking recipients into running malicious attachments.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. Check the domain the email came from, and if this domain is recognized within the organization. Scrutinize the attachments related to the email message. Monitor file-related actions taken related to the attachment.

## Variation 1: Usage of homograph characters detected in an email attachment(s) extension

Name: Usage of homograph characters detected in an email attachment(s) extension
Severity: Low
Description: Detected non-latin characters within an email attachment's extension(s). Detected characters resembling Latin letters within an email attachment(s) name. This method could be used as a method to evade text or file scanners and analyzers.
