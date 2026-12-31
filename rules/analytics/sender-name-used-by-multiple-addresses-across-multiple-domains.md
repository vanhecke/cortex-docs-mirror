# Sender name used by multiple addresses across multiple domains
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Phishing
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sender-name-used-by-multiple-addresses-across-multiple-domains

## Description

A single sender display name was observed over a short time period across multiple distinct sender email addresses spanning multiple sender FQDNs. This pattern of address rotation under a stable display name is uncommon and may suggest automated sending behavior.

## Attacker's goals

Impersonate a trusted identity by reusing a recognizable display name while distributing sending across multiple domains, so no single domain's reputation is degraded enough to trigger domain-scoped defenses.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Rapid high-volume sender name reuse (multiple domains)
Sev: Low

**Description:**
A single sender display name was observed across a large number of distinct sender email addresses spanning multiple sender FQDNs within a very short time window. The combination of cross-domain distribution, high address cardinality, and rapid sender identity reuse strongly suggests automated sending patterns.

### Rapid sender name reuse (multiple domains)

**Description:**
A single sender display name was observed across multiple distinct sender email addresses spanning multiple sender FQDNs within a short time window The combination of cross-domain distribution and rapid sender identity reuse may suggest an automated sending pattern.

### High-volume sender name reuse (multiple domains)
Sev: Low

**Description:**
A single sender display name was observed across a large number of distinct sender email addresses spanning multiple sender FQDNs. High address cardinality across multiple domains under a consistent display name is suspicious, and may indicate automated behavior used for evasion or scaling.
