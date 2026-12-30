# First seen Resent-From address in the organization

ID: analytics/first-seen-resent-from-address-in-the-organization
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email

An email was received with a Resent-From address that has not been observed in the organization in the last 30 days. Since the Resend mechanism should be constant and repetitive, a first-seen Resent-From address may indicate early phases of an attack, or a new user that configures a forwarding rule (by resent headers) to his organization's mailbox.

## Goal

Leverage the resend mechanism to bypass email security controls Deliver phishing or malicious payloads through a seemingly legitimate email forwarding chain Compromise internal accounts and use them to resend malicious content.

## Response

Verify whether the Resent-From address is known and legitimate within the organization. Check if the Resent-From address belongs to a public email provider, which may indicate an external threat. Review the email content for suspicious links, attachments, or social engineering attempts. Investigate the original sender and the full email chain for signs of tampering.

## Variation 1: First-seen Resent-From address from a public email provider

Name: First-seen Resent-From address from a public email provider
Severity: Low

## Variation 2: First-seen Resent-From internal address in the organization

Name: First-seen Resent-From internal address in the organization
Severity: Low

## Variation 3: First-seen Resent-From distribution list in the organization

Name: First-seen Resent-From distribution list in the organization
Severity: Low
