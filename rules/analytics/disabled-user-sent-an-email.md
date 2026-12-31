# Disabled user sent an email
Sev: Informational
Tactic: Persistence (TA0003); Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/disabled-user-sent-an-email

## Description

This email was sent from a user account that is disabled in the organization's identity provider. A disabled account should not send email. This could indicate incomplete offboarding, or that someone is misusing the account or its remaining delegate access.

## Attacker's goals

Send email from a legitimate but deactivated mailbox, or through its remaining delegate rights, to abuse residual access or exfiltrate data while evading account-based controls.

## Investigative actions

Confirm the account is disabled in the identity provider and when it was disabled. Review the account's recent sign-in activity and the mailbox's sent items around the send time. Verify the recipients and content of the message for signs of misuse or data exfiltration. Check whether the account was recently offboarded and whether mailbox access was expected to remain.

## Variations (fields that differ from the rule above)

### Disabled user sent an email on behalf of another user
Sev: Low

**Description:**
An email was sent from a disabled user account on behalf of another user.

### Disabled user sent an email as another user
Sev: Low

**Description:**
An email was sent from a disabled user account as another user.
