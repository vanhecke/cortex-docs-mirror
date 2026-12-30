# Potential Okta access limit breach

ID: analytics/potential-okta-access-limit-breach
Severity: Informational
Type: analytics_bioc
MITRE: Automated Collection (T1119), Valid Accounts (T1078)
Tactics: Collection (TA0009), Initial Access (TA0001)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

A user surpassed Okta's rate limit, leading to an access limit violation. This could suggest a potential account takeover attempt.

## Goal

An adversary may attempt to use a compromised account in an unusual way to harvest as much data as possible, which could result in exceeding the access limit policy.

## Response

Reach out to the user responsible for the alert to confirm the legitimacy of the activity. Examine the user's actions preceding and following the activation of the alert. Investigate abnormal logins, reported suspicious activities, new processes run, and recent configuration changes for any indicators of potential compromise. Assess the reputation of the IP address along with that of the Autonomous System Number (ASN).

## Variation 1: A breach in access limits within Okta, accompanied by suspicious characteristics

Name: A breach in access limits within Okta, accompanied by suspicious characteristics
Severity: Low
Description: The user exceeded the access threshold in Okta, triggering a violation alert.
