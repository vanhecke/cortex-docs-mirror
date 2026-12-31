# Usage of homograph characters detected in an email attachment(s) name
Sev: Informational
Tactic: Initial Access (TA0001); Stealth (TA0005)
Tech: Phishing: Spearphishing Attachment (T1566.001); Masquerading (T1036)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Evasion, Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/usage-of-homograph-characters-detected-in-an-email-attachment-s-name

## Description

Detected characters resembling Latin letters within an email attachment(s) name. This method could be used as a method to evade text or file scanners and analyzers.

## Attacker's goals

Evade file scanner defenses, tricking recipients into running malicious attachments.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. Check the domain the email came from, and if this domain is recognized within the organization. Scrutinize the attachments related to the email message. Monitor file-related actions taken related to the attachment.

## Variations (fields that differ from the rule above)

### Usage of homograph characters detected in an email attachment(s) extension
Sev: Low

**Description:**
Detected non-latin characters within an email attachment's extension(s). Detected characters resembling Latin letters within an email attachment(s) name. This method could be used as a method to evade text or file scanners and analyzers.
