# First-seen email from mailbox owner to external recipient's address in the last 30 days

ID: analytics/first-seen-email-from-mailbox-owner-to-external-recipient-s-address-in-the-last-30-days
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Exfiltration, Account Takeover

Internal sender initiated first-time communication with an external recipient in the last 30 days.

## Goal

Extracting valuable information outside the company.

## Response

Check the content of the email that was sent. Review the external recipient address and assess its reputation. Review past emails sent from this mailbox for any suspicious activity. Check for unusual emails sent to this recipient's address. Monitor further action taken, such as accessing to private keys, API tokens and sensitive data.

## Variation 1: First-time email to the disposable domain

Name: First-time email to the disposable domain
Severity: Low
Description: Internal sender emailed to external address(es) with disposable domain.

## Variation 2: First-time email from organization's domain with the external recipient's domain in the last 30 days

Name: First-time email from organization's domain with the external recipient's domain in the last 30 days
Description: Internal sender emailed an external address belonging to a domain seen for the first time by the organization domain in the last 30 days.

## Variation 3: First-time email from organization with the external recipient in the last 30 days

Name: First-time email from organization with the external recipient in the last 30 days
Description: Internal sender emailed to external address(es) that first-seen by the the whole organization in the last 30 days.

## Variation 4: First-time email from organization's domain to the external recipient in the last 30 days

Name: First-time email from organization's domain to the external recipient in the last 30 days
Description: Internal sender emailed to external address(es) that first-seen by the organization domain in the last 30 days.

## Variation 5: First-time email from mailbox owner to the external recipient's domain in the last 30 days

Name: First-time email from mailbox owner to the external recipient's domain in the last 30 days
Description: Internal sender emailed to external address(es) with domain that first-seen by that sender in the last 30 days.

## Variation 6: First-time outbound email from mailbox owner to multiple external recipients without any internal recipients in the last 30 days

Name: First-time outbound email from mailbox owner to multiple external recipients without any internal recipients in the last 30 days
Description: Internal sender emailed first-time to multiple external recipients with no internal recipients included in the last 30 days.
