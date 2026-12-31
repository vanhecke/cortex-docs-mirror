# Suspicious sending domain with sender address randomization
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Phishing
ActP: 14 Days
TestP: 30 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-sending-domain-with-sender-address-randomization

## Description

Multiple messages from a single sender domain were observed over a short period, each using a unique sender address. This per-message sender randomization is uncommon for legitimate senders and suggests automated behavior.

## Attacker's goals

Trick the user into clicking a link, while avoiding detection.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### High-volume sender domain with per-message sender randomization

**Description:**
A high volume of emails was observed from a single sending domain over a short time period, each using a unique sender address. This high volume per-message sender randomization is uncommon for legitimate senders and suggests automated behavior.
