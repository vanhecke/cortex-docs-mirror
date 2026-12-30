# Unrecognized internal address (AAD mismatch)

ID: analytics/unrecognized-internal-address-aad-mismatch
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Employee Impersonation, Spear Phishing

An email was received from an address using an internal domain, but the sender is not found in Active Directory. This may indicate an impersonation attempt or domain spoofing.

## Goal

The attacker aims to impersonate an internal user to gain trust, bypass security controls, and potentially extract sensitive information or distribute malicious content through internal-looking emails.

## Response

Verify if the sender address exists in Active Directory. Check historical email activity from the spoofed address. Review email headers for spoofing indicators (SPF, DKIM, DMARC failures). Identify if recipients engaged with the email (clicked links, downloaded attachments). Correlate with other alerts involving the same sender or domain.
