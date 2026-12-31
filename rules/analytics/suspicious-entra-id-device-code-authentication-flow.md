# Suspicious Entra ID Device Code Authentication Flow
Sev: Informational
Tactic: Persistence (TA0003); Lateral Movement (TA0008)
Tech: Account Manipulation (T1098); Use Alternate Authentication Material (T1550)
ReqData: Azure Audit Log
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-entra-id-device-code-authentication-flow

## Description

A user authenticated via Entra ID device code flow.

## Attacker's goals

An adversary may leverage an access token generated from a device code authentication flow to gain unauthorized access to tenant resources, which can aid in bypassing multi-factor authentication (MFA) and avoiding traditional endpoint detection.

## Investigative actions

Validate if the account is authorized to use device flow to access resources. Examine possible logins from the IP address. Follow further actions done by the account and the IP address.

## Variations (fields that differ from the rule above)

### Suspicious Entra ID Device Code Authentication Flow with suspicious characteristics
Sev: Medium

### Suspicious Entra ID Device Code Authentication Flow from a risky IP address
Sev: Low

### Suspicious Entra ID Device Code Authentication Flow with Entra Identity Protection risk
Sev: Low
