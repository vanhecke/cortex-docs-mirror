# External email with a single internal recipient hidden in BCC

ID: analytics/external-email-with-a-single-internal-recipient-hidden-in-bcc
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email

External email with mailbox owner hidden in BCC as the only internal recipient.

## Goal

BCC enables sending the same email to multiple hidden recipients without revealing them to each other.

## Response

Review the headers and content for patterns or anomalies. Assess the email's context and attack techniques to determine the potential risk. Investigate if similar patterns have occurred recently across the organization.

## Variation 1: External email with only a hidden internal BCC recipient

Name: External email with only a hidden internal BCC recipient
Description: External email with no visible recipients, mailbox owner is hidden in BCC.
