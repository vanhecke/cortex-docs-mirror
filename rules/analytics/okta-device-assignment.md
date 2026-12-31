# Okta device assignment
Sev: Informational
Tactic: Initial Access (TA0001); Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: 6 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/okta-device-assignment

## Description

A device was assigned as an Okta MFA device to a user.

## Attacker's goals

For purposes of maintaining persistence, an attacker could potentially register his device with various accounts that have been compromised.

## Investigative actions

Confirm that the device assignments were intentionally made by the users and are legitimate. Examine the IP address and assess its reputation. Continue monitoring the accounts for any subsequent actions that may indicate suspicious behavior.

## Variations (fields that differ from the rule above)

### A suspicious assignment of a mobile device to multiple users
Sev: Low

**Description:**
A single device is being used as an Okta MFA device by multiple users.
