# Microsoft Configuration Manager device registration and policy request

ID: analytics/microsoft-configuration-manager-device-registration-and-policy-request
Severity: Informational
Type: analytics
MITRE: Valid Accounts: Domain Accounts (T1078.002), Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006), Privilege Escalation (TA0004)
Data sources: XDR Agent
Modules: Identity Analytics
Tags: Microsoft SCCM Analytics

A user registered a device and requested a Microsoft Configuration Manager policy.

## Goal

An attacker aims to extract plaintext credentials of the Network Access Account (NAA) from an SCCM environment, enabling unauthorized access to resources and lateral movement within the network.

## Response

Verify the activity with the performing user. Review related logs (e.g., Active Directory, SCCM logs) to identify the source of the modification and associated accounts. Look for unusual logins using the Network Access Account (NAA), on systems or at times that deviate from normal patterns. Looking for signs of credential extraction, such as tools or scripts.

## Variation 1: Suspicious Microsoft Configuration Manager device registration and policy request

Name: Suspicious Microsoft Configuration Manager device registration and policy request
Severity: Low
Description: A suspicious process registered a new device and requested policies from Microsoft Configuration Manager, triggering a suspicious activity alert due to unusual characteristics.
