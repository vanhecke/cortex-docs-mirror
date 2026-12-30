# Sender name used by multiple addresses from one domain

ID: analytics/sender-name-used-by-multiple-addresses-from-one-domain
Severity: Informational
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing

A single sender display name was observed over a short time period across multiple distinct sender email addresses that share the same sender FQDN. This pattern of local-part rotation under a stable display name within a single domain is uncommon and may suggest automated sending behavior.

## Goal

Impersonate a trusted identity by reusing a recognizable display name while rotating the local-part of the sender address under an FQDN they control, evading per-mailbox reputation checks.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: Rapid high-volume sender name reuse (one domain)

Name: Rapid high-volume sender name reuse (one domain)
Description: A single sender display name was observed across numerous distinct sender email addresses sharing the same sender FQDN within a very short time period. The combination of high address variation and a compressed time frame under a single display name is uncommon and highly suggests an automated sending behavior.

## Variation 2: Rapid sender name reuse (one domain)

Name: Rapid sender name reuse (one domain)
Description: A single sender display name was observed across multiple distinct sender email addresses sharing the same sender FQDN within only a few minutes. Rapid local-part rotation under a consistent sender identity may indicate automated sending activity.

## Variation 3: High-volume sender name reuse (one domain)

Name: High-volume sender name reuse (one domain)
Description: A single sender display name was observed across a large number of distinct sender email addresses sharing the same sender FQDN during the observation period. High address cardinality under a consistent sender identity may indicate automated or coordinated sender address rotation.
