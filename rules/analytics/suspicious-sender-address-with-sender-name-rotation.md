# Suspicious sender address with sender name rotation
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Phishing
ActP: 14 Days
TestP: 2 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-sender-address-with-sender-name-rotation

## Description

A single sender address was observed over a short time period with many distinct sender names. This pattern of sender name rotation under a single sender address is uncommon and may suggest automated sending behavior.

## Attacker's goals

Impersonate a trusted identity by reusing a stable address while rotating the sender name, making detection harder.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Suspicious sender address with high-volume sender name rotation
Sev: Low

**Description:**
A single sender address was observed over a short time period with numerous amount of distinct sender names. This pattern of massive sender name rotation under a single sender address is uncommon and highly suggests automated sending behavior.
