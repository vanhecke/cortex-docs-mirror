# Usage of homograph characters detected in an email's from header

ID: analytics/usage-of-homograph-characters-detected-in-an-email-s-from-header
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036), Social Engineering: Impersonation (T1684.001)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Evasion

Detected characters resembling Latin letters within an email's From header. This could indicate an attempt to impersonate a well-known brand or impersonate someone's identity. This could also be used as a method to evade text scanners and analyzers.

## Goal

Impersonate known legitimate brands or evade defenses, tricking recipients into clicking on malicious links or attachments.

## Response

Check the characters in the email address for any characters that might look slightly different. Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. Check the domain the email came from, and if this domain is recognized within the organization. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
