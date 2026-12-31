# Usage of homograph characters detected in an email's from header
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading (T1036); Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Evasion
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/usage-of-homograph-characters-detected-in-an-email-s-from-header

## Description

Detected characters resembling Latin letters within an email's From header. This could indicate an attempt to impersonate a well-known brand or impersonate someone's identity. This could also be used as a method to evade text scanners and analyzers.

## Attacker's goals

Impersonate known legitimate brands or evade defenses, tricking recipients into clicking on malicious links or attachments.

## Investigative actions

Check the characters in the email address for any characters that might look slightly different. Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. Check the domain the email came from, and if this domain is recognized within the organization. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
