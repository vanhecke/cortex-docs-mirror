# Outbound email includes an external BCC recipient observed for the first time

ID: analytics/outbound-email-includes-an-external-bcc-recipient-observed-for-the-first-time
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Exfiltration

Internal sender BCC'd an external recipient whose address has not been observed in prior communications.

## Goal

Use BCC to covertly exfiltrate data to an unusual external recipient without visibility to other recipients or monitoring systems.

## Response

Review headers and content for anomalies or potential exposure of sensitive data. Assess the email's context and attack techniques to determine the potential risk. Investigate if similar patterns have occurred recently across the organization.

## Variation 1: Outbound email sent to an unknown external BCC recipient with no To or CC addresses

Name: Outbound email sent to an unknown external BCC recipient with no To or CC addresses
Severity: Low
