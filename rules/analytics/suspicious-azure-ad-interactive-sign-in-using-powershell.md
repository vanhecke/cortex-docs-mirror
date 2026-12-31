# Suspicious Azure AD interactive sign-in using PowerShell
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: AzureAD
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-azure-ad-interactive-sign-in-using-powershell

## Description

A user interactively logged in to Azure AD via PowerShell.

## Attacker's goals

The attacker attempts to gain access to the organization's resources.

## Investigative actions

Analyze the actions taken by the user during the session and verify that this is a legitimate session. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).

## Variations (fields that differ from the rule above)

### Unusual Azure AD interactive sign-in using PowerShell
Sev: Low

**Description:**
A user interactively logged in to Azure AD via PowerShell from an unusual geolocation or ASN.
