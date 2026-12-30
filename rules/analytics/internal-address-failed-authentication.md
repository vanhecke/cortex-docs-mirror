# Internal address failed authentication

ID: analytics/internal-address-failed-authentication
Severity: Informational
Type: analytics_bioc
MITRE: Social Engineering: Impersonation (T1684.001)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Spoofing

An email message with a sender address matching an internal domain has failed authentication checks, while sender behavior does not match known legitimate infrastructure patterns. This may indicate internal domain impersonation or an unrecognized sending source.

## Goal

Impersonate internal users or familiar individuals. Trick users into clicking on malicious links or attachments.

## Response

Check the email address for any unusual spellings. Check the email address for any missing letters. Verify the sender's domain to confirm its legitimacy. Examine the sender's IP address and reputation. Verify the domain's connection to the IP address and investigate the reason SPF didn't pass. Verify whether the sender's IP address has appeared in different log sources before. Verify if the sender's IP address is identifiable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
