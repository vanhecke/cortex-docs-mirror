# AWS user creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Create Account: Cloud Account (T1136.003)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-user-creation

## Description

An AWS user creation was attempted.

## Attacker's goals

Maintaining persistence by creating backdoor users or malicious resources, ensuring ongoing access even if their initial entry is detected.

## Investigative actions

Check which user was created. Investigate the created user role and permissions. Verify the user who created the new identity is aware of this action. Review the recent history of IAM user creation performed by {identity_name} — a spike may indicate scripted persistence. Determine the typical role of {identity_name} (e.g., IT/DevOps) and whether user creation is expected for this identity. Be aware of any suspicious activity originating from the new user.

## Variations (fields that differ from the rule above)

### AWS user creation from an unfamiliar IP address
Sev: Low
