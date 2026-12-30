# User signed in to an application via Power Automate for the first time

ID: analytics/user-signed-in-to-an-application-via-power-automate-for-the-first-time
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Automated Exfiltration (T1020)
Tactics: Initial Access (TA0001), Exfiltration (TA0010)
Data sources: AzureAD
Modules: Identity Threat Module, SaaS Threat Detection

A user signed in to an application via Power Automate for the first time. This may be indicative of a compromised account.

## Goal

Use automation flows to automate data exfiltration, C2 communication, lateral movement and evade DLP solutions.

## Response

Check if this was a desired behavior as part of the automation flow.* Analyze the actions taken by the user during the session and verify that this is a legitimate session. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Look for signs of different data exfiltration via email, shared links or uploads to online storage.

## Variation 1: User signed in to an uncommon application via Power Automate for the first time

Name: User signed in to an uncommon application via Power Automate for the first time
Severity: Low
Description: A user signed in to an uncommon application via Power Automate for the first time. This may be indicative of a compromised account.
