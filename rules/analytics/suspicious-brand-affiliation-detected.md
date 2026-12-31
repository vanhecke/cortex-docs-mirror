# Suspicious brand affiliation detected
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Brand Impersonation
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/suspicious-brand-affiliation-detected

## Description

The sender's name or address suggests association with a recognized brand, but the email address doesn't match established patterns for that brand.

## Attacker's goals

Trick the user on clicking the link, while avoiding detection.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
