# Outbound email includes an external BCC recipient observed for the first time
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/outbound-email-includes-an-external-bcc-recipient-observed-for-the-first-time

## Description

Internal sender BCC'd an external recipient whose address has not been observed in prior communications.

## Attacker's goals

Use BCC to covertly exfiltrate data to an unusual external recipient without visibility to other recipients or monitoring systems.

## Investigative actions

Review headers and content for anomalies or potential exposure of sensitive data. Assess the email's context and attack techniques to determine the potential risk. Investigate if similar patterns have occurred recently across the organization.

## Variations (fields that differ from the rule above)

### Outbound email sent to an unknown external BCC recipient with no To or CC addresses
Sev: Low
