# Potential Okta access limit breach
Sev: Informational
Tactic: Collection (TA0009); Initial Access (TA0001)
Tech: Automated Collection (T1119); Valid Accounts (T1078)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/potential-okta-access-limit-breach

## Description

A user surpassed Okta's rate limit, leading to an access limit violation. This could suggest a potential account takeover attempt.

## Attacker's goals

An adversary may attempt to use a compromised account in an unusual way to harvest as much data as possible, which could result in exceeding the access limit policy.

## Investigative actions

Reach out to the user responsible for the alert to confirm the legitimacy of the activity. Examine the user's actions preceding and following the activation of the alert. Investigate abnormal logins, reported suspicious activities, new processes run, and recent configuration changes for any indicators of potential compromise. Assess the reputation of the IP address along with that of the Autonomous System Number (ASN).

## Variations (fields that differ from the rule above)

### A breach in access limits within Okta, accompanied by suspicious characteristics
Sev: Low

**Description:**
The user exceeded the access threshold in Okta, triggering a violation alert.
