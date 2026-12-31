# User signed in to an application via Power Automate for the first time
Sev: Informational
Tactic: Initial Access (TA0001); Exfiltration (TA0010)
Tech: Valid Accounts (T1078); Automated Exfiltration (T1020)
ReqData: AzureAD
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-signed-in-to-an-application-via-power-automate-for-the-first-time

## Description

A user signed in to an application via Power Automate for the first time. This may be indicative of a compromised account.

## Attacker's goals

Use automation flows to automate data exfiltration, C2 communication, lateral movement and evade DLP solutions.

## Investigative actions

Check if this was a desired behavior as part of the automation flow.* Analyze the actions taken by the user during the session and verify that this is a legitimate session. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Look for signs of different data exfiltration via email, shared links or uploads to online storage.

## Variations (fields that differ from the rule above)

### User signed in to an uncommon application via Power Automate for the first time
Sev: Low

**Description:**
A user signed in to an uncommon application via Power Automate for the first time. This may be indicative of a compromised account.
