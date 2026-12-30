# Suspicious Entra ID Device Code Authentication Flow

ID: analytics/suspicious-entra-id-device-code-authentication-flow
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Use Alternate Authentication Material (T1550)
Tactics: Persistence (TA0003), Lateral Movement (TA0008)
Data sources: Azure Audit Log
Modules: Identity Threat Module

A user authenticated via Entra ID device code flow.

## Goal

An adversary may leverage an access token generated from a device code authentication flow to gain unauthorized access to tenant resources, which can aid in bypassing multi-factor authentication (MFA) and avoiding traditional endpoint detection.

## Response

Validate if the account is authorized to use device flow to access resources. Examine possible logins from the IP address. Follow further actions done by the account and the IP address.

## Variation 1: Suspicious Entra ID Device Code Authentication Flow with suspicious characteristics

Name: Suspicious Entra ID Device Code Authentication Flow with suspicious characteristics
Severity: Medium

## Variation 2: Suspicious Entra ID Device Code Authentication Flow from a risky IP address

Name: Suspicious Entra ID Device Code Authentication Flow from a risky IP address
Severity: Low

## Variation 3: Suspicious Entra ID Device Code Authentication Flow with Entra Identity Protection risk

Name: Suspicious Entra ID Device Code Authentication Flow with Entra Identity Protection risk
Severity: Low
