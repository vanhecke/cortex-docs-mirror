# Suspicious sender exhibiting automated sending patterns
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Phishing
ActP: 14 Days
TestP: 30 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-sender-exhibiting-automated-sending-patterns

## Description

Multiple messages from a single sender were observed over a short period, all having the same subject and differing body content. This repetitive pattern may indicate automated or scripted behavior.

## Attacker's goals

Trick the user into clicking a link, while avoiding detection.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Suspicious sender with high-volume automated sending patterns

**Description:**
A high volume of messages was observed from a single sender address within a short time period, all sharing the same subject line but containing different body content. This elevated and repetitive pattern may indicate automated or scripted behavior at scale.
