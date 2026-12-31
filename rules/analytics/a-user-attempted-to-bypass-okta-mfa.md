# A user attempted to bypass Okta MFA
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Modify Authentication Process (T1556); Multi-Factor Authentication Request Generation (T1621)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-attempted-to-bypass-okta-mfa

## Description

A user may have attempted to bypass Okta MFA.

## Attacker's goals

An attacker is attempting to gain access to an account secured with MFA.

## Investigative actions

Contact the user who attempted to bypass MFA and ensure the request was legitimate. Check if the user successfully authenticated after the event.

## Variations (fields that differ from the rule above)

### A successful bypass of Okta MFA

**Description:**
Suspicious MFA bypass attempt in Okta.
