# Hidden HTML elements detected in the email

ID: analytics/hidden-html-elements-detected-in-the-email
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566), Obfuscated Files or Information (T1027)
Tactics: Initial Access (TA0001), Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email

Detected hidden elements within an email HTML.

## Goal

Bypass security filters and evade detection mechanisms such as HTML parsers and content scanners.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: Visual-semantic phishing evasion detected in email

Name: Visual-semantic phishing evasion detected in email
Severity: Medium
Description: The visual message presented to the recipient deceptively conflicts with the underlying HTML text.

## Variation 2: Visible content differs from HTML text in marketing or spam email

Name: Visible content differs from HTML text in marketing or spam email
Severity: Low
Description: The message displayed to the recipient differs in meaning from the text extracted from the email's HTML.
