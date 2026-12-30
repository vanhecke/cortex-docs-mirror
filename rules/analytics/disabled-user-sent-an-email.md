# Disabled user sent an email

ID: analytics/disabled-user-sent-an-email
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Persistence (TA0003), Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email

This email was sent from a user account that is disabled in the organization's identity provider. A disabled account should not send email. This could indicate incomplete offboarding, or that someone is misusing the account or its remaining delegate access.

## Goal

Send email from a legitimate but deactivated mailbox, or through its remaining delegate rights, to abuse residual access or exfiltrate data while evading account-based controls.

## Response

Confirm the account is disabled in the identity provider and when it was disabled. Review the account's recent sign-in activity and the mailbox's sent items around the send time. Verify the recipients and content of the message for signs of misuse or data exfiltration. Check whether the account was recently offboarded and whether mailbox access was expected to remain.

## Variation 1: Disabled user sent an email on behalf of another user

Name: Disabled user sent an email on behalf of another user
Severity: Low
Description: An email was sent from a disabled user account on behalf of another user.

## Variation 2: Disabled user sent an email as another user

Name: Disabled user sent an email as another user
Severity: Low
Description: An email was sent from a disabled user account as another user.
