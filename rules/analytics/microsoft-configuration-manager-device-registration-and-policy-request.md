# Microsoft Configuration Manager device registration and policy request
Sev: Informational
Tactic: Credential Access (TA0006); Privilege Escalation (TA0004)
Tech: Valid Accounts: Domain Accounts (T1078.002); Unsecured Credentials (T1552)
ReqData: XDR Agent
DetMods: Identity Analytics
Tags: Microsoft SCCM Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-configuration-manager-device-registration-and-policy-request

## Description

A user registered a device and requested a Microsoft Configuration Manager policy.

## Attacker's goals

An attacker aims to extract plaintext credentials of the Network Access Account (NAA) from an SCCM environment, enabling unauthorized access to resources and lateral movement within the network.

## Investigative actions

Verify the activity with the performing user. Review related logs (e.g., Active Directory, SCCM logs) to identify the source of the modification and associated accounts. Look for unusual logins using the Network Access Account (NAA), on systems or at times that deviate from normal patterns. Looking for signs of credential extraction, such as tools or scripts.

## Variations (fields that differ from the rule above)

### Suspicious Microsoft Configuration Manager device registration and policy request
Sev: Low

**Description:**
A suspicious process registered a new device and requested policies from Microsoft Configuration Manager, triggering a suspicious activity alert due to unusual characteristics.
