# Punycode characters detected in URL(s)
Sev: Informational
Tactic: Stealth (TA0005); Execution (TA0002)
Tech: Masquerading (T1036); User Execution (T1204)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Malicious URLs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/punycode-characters-detected-in-url-s

## Description

Punycode character(s) detected within URL(s) in email content.

## Attacker's goals

Cause a different URL to be presented to the user as a legitimate URL, prompting user engagement.

## Investigative actions

Examine the sender's IP address and reputation. Check the email address and content for any unusual spellings, missing letters, or unknown domains. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
