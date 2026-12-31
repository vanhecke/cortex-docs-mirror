# Near-empty email from an external sender
Sev: Informational
Tactic: Reconnaissance (TA0043)
Tech: Gather Victim Identity Information (T1589)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Reconnaissance
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/near-empty-email-from-an-external-sender

## Description

The email was sent from an external sender and contains minimal content. Near-empty emails from external sources are uncommon and may be used to bypass content-based detection or prompt user interaction without clear context.

## Attacker's goals

Attackers send reconnaissance emails to explore an organization's email security by verifying email address validity and testing spam filter effectiveness. The gathered information enables them to craft more precise and effective attacks, such as phishing or business email compromise (BEC).

## Investigative actions

Check the content of the body and whether it has any relevance to the recipients. Check the email address for any unusual spellings. Check the email address for any missing letters. Verify the sender's address to confirm its legitimacy. Check for previous emails from the sender's address. Verify whether the sender's IP address has appeared in different log sources before.

## Variations (fields that differ from the rule above)

### Blank email with an inline attachment from an external sender

**Description:**
This email was sent from an external sender and contains no readable message content, but includes an inline attachment. Empty emails with embedded content are often used to obscure the intent of the message and may be associated with phishing or malware delivery attempts.

### Blank email with an attachment from an external sender

**Description:**
The email was sent from an external sender and contains no message content while including an attachment. Attachment-only emails from external sources can be used to entice recipients into opening potentially malicious files without contextual information.

### Empty email from an external sender

**Description:**
The email was sent from an external sender and contains no subject or message content. While not always malicious, completely empty emails are unusual and may be part of reconnaissance, delivery testing, or social engineering activity.
