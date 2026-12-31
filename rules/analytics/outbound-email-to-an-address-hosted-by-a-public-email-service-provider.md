# Outbound email to an address hosted by a public email service provider
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Exfiltration, Account Takeover
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/outbound-email-to-an-address-hosted-by-a-public-email-service-provider

## Description

Internal sender emailed to an address hosted by a public email service provider.

## Attacker's goals

Extracting valuable information outside the company.

## Investigative actions

Check the content of the email that was sent. Review the external recipient address and assess its reputation. Review past emails sent from this mailbox for any suspicious activity. Check for unusual emails sent to this recipient's address. Monitor further action taken, such as accessing to private keys, API tokens and sensitive data.

## Variations (fields that differ from the rule above)

### Outbound email to a single address hosted by a public email service provider

**Description:**
Internal sender emailed to a single recipient with public email service provider.
