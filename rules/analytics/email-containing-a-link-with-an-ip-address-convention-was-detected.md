# Email containing a link with an IP address convention was detected
Sev: Informational
Tactic: Stealth (TA0005); Execution (TA0002)
Tech: Masquerading (T1036); User Execution (T1204)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Malicious URLs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/email-containing-a-link-with-an-ip-address-convention-was-detected

## Description

A link with IP address convention was detected within the email body.

## Attacker's goals

Trick the user into clicking the link, while avoiding detection.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
