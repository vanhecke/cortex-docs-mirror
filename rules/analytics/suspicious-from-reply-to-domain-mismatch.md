# Suspicious From / Reply-To domain mismatch

ID: analytics/suspicious-from-reply-to-domain-mismatch
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Spear Phishing

An email has a mismatch between its From address and Reply-To address: replies are redirected via the Reply-To header to an address whose domain does not align with the From domain, and this From-domain -> Reply-To-domain relationship has been observed for fewer than 3 days in the organization's history.

## Goal

The attacker relies on a trusted-looking From address to earn recipient confidence while silently steering the victim's replies to an attacker-controlled mailbox.

## Response

Compare the From address domain with the Reply-To address domain. Verify whether the Reply-To address belongs to an approved third-party sending service or known workflow. Review whether the sender has consistently used this Reply-To address in prior legitimate email. Check email authentication results (SPF, DKIM, DMARC) for the sending domain. Determine whether any recipient replied to the Reply-To address.

## Variation 1: From / Reply-To domain mismatch with a first-seen cross-organization redirect

Name: From / Reply-To domain mismatch with a first-seen cross-organization redirect
Description: An email has a mismatch between its From address and Reply-To address: replies are redirected via the Reply-To header to a domain that does not align with the From domain, and this From-domain -> Reply-To-domain relationship has never been observed in the organization's history.
