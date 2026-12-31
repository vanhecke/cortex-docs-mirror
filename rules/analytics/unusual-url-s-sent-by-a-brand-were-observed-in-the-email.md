# Unusual URL(s) sent by a brand were observed in the email
Sev: Informational
Tactic: Initial Access (TA0001); Stealth (TA0005)
Tech: Phishing: Spearphishing Link (T1566.002); Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/unusual-url-s-sent-by-a-brand-were-observed-in-the-email

## Description

A URL that is not usually associated with the brand has been detected.

## Attacker's goals

Trick the user into clicking a link while avoiding detection.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
