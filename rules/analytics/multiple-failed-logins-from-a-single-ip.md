# Multiple failed logins from a single IP
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Trusted Relationship (T1199); Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/multiple-failed-logins-from-a-single-ip

## Description

Multiple failed logins were observed in a short period of time from a single external IP. The IP is not a known identity provider.

## Attacker's goals

Gain initial access to the cloud console.

## Investigative actions

Check if the IP is a known IP. Check if a successful login from the same IP occurred after the failed login attempts.

## Variations (fields that differ from the rule above)

### Multiple failed logins from an unknown IP
Sev: Medium

**Description:**
Multiple failed logins were observed in a short period of time from a single external IP. The IP is not a known identity provider. The IP is not a known IP in the organization. This could indicate on an active brute force attempt.

### Multiple failed logins from a single IP by a compromised AWS access key
Sev: High
