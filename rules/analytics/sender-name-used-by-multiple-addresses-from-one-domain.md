# Sender name used by multiple addresses from one domain
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Phishing
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sender-name-used-by-multiple-addresses-from-one-domain

## Description

A single sender display name was observed over a short time period across multiple distinct sender email addresses that share the same sender FQDN. This pattern of local-part rotation under a stable display name within a single domain is uncommon and may suggest automated sending behavior.

## Attacker's goals

Impersonate a trusted identity by reusing a recognizable display name while rotating the local-part of the sender address under an FQDN they control, evading per-mailbox reputation checks.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Rapid high-volume sender name reuse (one domain)

**Description:**
A single sender display name was observed across numerous distinct sender email addresses sharing the same sender FQDN within a very short time period. The combination of high address variation and a compressed time frame under a single display name is uncommon and highly suggests an automated sending behavior.

### Rapid sender name reuse (one domain)

**Description:**
A single sender display name was observed across multiple distinct sender email addresses sharing the same sender FQDN within only a few minutes. Rapid local-part rotation under a consistent sender identity may indicate automated sending activity.

### High-volume sender name reuse (one domain)

**Description:**
A single sender display name was observed across a large number of distinct sender email addresses sharing the same sender FQDN during the observation period. High address cardinality under a consistent sender identity may indicate automated or coordinated sender address rotation.
