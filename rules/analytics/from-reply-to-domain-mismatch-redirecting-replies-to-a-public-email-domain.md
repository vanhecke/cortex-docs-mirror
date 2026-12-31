# From / Reply-To domain mismatch redirecting replies to a public email domain
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Spear Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/from-reply-to-domain-mismatch-redirecting-replies-to-a-public-email-domain

## Description

An email has a mismatch between its From address and Reply-To address: replies are redirected via the Reply-To header to a public email domain (e.g. gmail.com, outlook.com) that does not align with the From domain. Attackers frequently use free public email services to collect replies from phishing campaigns.

## Attacker's goals

The attacker relies on a trusted-looking From address to earn recipient confidence while silently steering the victim's replies to a free public email account that is easy to create and difficult to trace.

## Investigative actions

Compare the From address domain with the Reply-To address domain. Verify whether the Reply-To address belongs to a known public email provider (e.g. Gmail, Outlook, Yahoo). Review whether the sender has consistently used this Reply-To address in prior legitimate email. Check email authentication results (SPF, DKIM, DMARC) for the sending domain. Determine whether any recipient replied to the Reply-To address.
