# Internal address failed authentication
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Spoofing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/internal-address-failed-authentication

## Description

An email message with a sender address matching an internal domain has failed authentication checks, while sender behavior does not match known legitimate infrastructure patterns. This may indicate internal domain impersonation or an unrecognized sending source.

## Attacker's goals

Impersonate internal users or familiar individuals. Trick users into clicking on malicious links or attachments.

## Investigative actions

Check the email address for any unusual spellings. Check the email address for any missing letters. Verify the sender's domain to confirm its legitimacy. Examine the sender's IP address and reputation. Verify the domain's connection to the IP address and investigate the reason SPF didn't pass. Verify whether the sender's IP address has appeared in different log sources before. Verify if the sender's IP address is identifiable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
