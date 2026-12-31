# Suspicious From / Reply-To domain mismatch
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Spear Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/suspicious-from-reply-to-domain-mismatch

## Description

An email has a mismatch between its From address and Reply-To address: replies are redirected via the Reply-To header to an address whose domain does not align with the From domain, and this From-domain -> Reply-To-domain relationship has been observed for fewer than 3 days in the organization's history.

## Attacker's goals

The attacker relies on a trusted-looking From address to earn recipient confidence while silently steering the victim's replies to an attacker-controlled mailbox.

## Investigative actions

Compare the From address domain with the Reply-To address domain. Verify whether the Reply-To address belongs to an approved third-party sending service or known workflow. Review whether the sender has consistently used this Reply-To address in prior legitimate email. Check email authentication results (SPF, DKIM, DMARC) for the sending domain. Determine whether any recipient replied to the Reply-To address.

## Variations (fields that differ from the rule above)

### From / Reply-To domain mismatch with a first-seen cross-organization redirect

**Description:**
An email has a mismatch between its From address and Reply-To address: replies are redirected via the Reply-To header to a domain that does not align with the From domain, and this From-domain -> Reply-To-domain relationship has never been observed in the organization's history.
