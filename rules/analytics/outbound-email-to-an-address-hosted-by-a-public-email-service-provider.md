# Outbound email to an address hosted by a public email service provider

ID: analytics/outbound-email-to-an-address-hosted-by-a-public-email-service-provider
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Exfiltration, Account Takeover

Internal sender emailed to an address hosted by a public email service provider.

## Goal

Extracting valuable information outside the company.

## Response

Check the content of the email that was sent. Review the external recipient address and assess its reputation. Review past emails sent from this mailbox for any suspicious activity. Check for unusual emails sent to this recipient's address. Monitor further action taken, such as accessing to private keys, API tokens and sensitive data.

## Variation 1: Outbound email to a single address hosted by a public email service provider

Name: Outbound email to a single address hosted by a public email service provider
Description: Internal sender emailed to a single recipient with public email service provider.
