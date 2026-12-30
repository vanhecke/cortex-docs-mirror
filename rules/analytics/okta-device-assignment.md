# Okta device assignment

ID: analytics/okta-device-assignment
Severity: Informational
Type: analytics
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Persistence (TA0003)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

A device was assigned as an Okta MFA device to a user.

## Goal

For purposes of maintaining persistence, an attacker could potentially register his device with various accounts that have been compromised.

## Response

Confirm that the device assignments were intentionally made by the users and are legitimate. Examine the IP address and assess its reputation. Continue monitoring the accounts for any subsequent actions that may indicate suspicious behavior.

## Variation 1: A suspicious assignment of a mobile device to multiple users

Name: A suspicious assignment of a mobile device to multiple users
Severity: Low
Description: A single device is being used as an Okta MFA device by multiple users.
