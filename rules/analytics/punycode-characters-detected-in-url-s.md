# Punycode characters detected in URL(s)

ID: analytics/punycode-characters-detected-in-url-s
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036), User Execution (T1204)
Tactics: Stealth (TA0005), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

Punycode character(s) detected within URL(s) in email content.

## Goal

Cause a different URL to be presented to the user as a legitimate URL, prompting user engagement.

## Response

Examine the sender's IP address and reputation. Check the email address and content for any unusual spellings, missing letters, or unknown domains. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
