# Hidden HTML elements detected in the email
Sev: Informational
Tactic: Initial Access (TA0001); Stealth (TA0005)
Tech: Phishing (T1566); Obfuscated Files or Information (T1027)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/hidden-html-elements-detected-in-the-email

## Description

Detected hidden elements within an email HTML.

## Attacker's goals

Bypass security filters and evade detection mechanisms such as HTML parsers and content scanners.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Visual-semantic phishing evasion detected in email
Sev: Medium

**Description:**
The visual message presented to the recipient deceptively conflicts with the underlying HTML text.

### Visible content differs from HTML text in marketing or spam email
Sev: Low

**Description:**
The message displayed to the recipient differs in meaning from the text extracted from the email's HTML.
