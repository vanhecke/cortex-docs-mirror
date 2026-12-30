# Potential extraction of NAA Account Credentials in Microsoft Configuration Manager

ID: analytics/potential-extraction-of-naa-account-credentials-in-microsoft-configuration-manager
Severity: Low
Type: analytics
MITRE: Unsecured Credentials (T1552), Deobfuscate/Decode Files or Information (T1140), Credentials from Password Stores (T1555)
Tactics: Credential Access (TA0006), Stealth (TA0005)
Data sources: Azure Audit Log, AzureAD, AzureAD Audit Log, Microsoft Graph Logs, Office 365 Audit, Okta, Okta Audit Log, Palo Alto Networks Firewall EAL Logs, Palo Alto Networks Firewall threat Logs, Palo Alto Networks Global Protect, Third-Party VPNs, Slack Audit Log, XDR Agent, XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Microsoft SCCM Analytics

Possible user attempt to deobfuscate Network Access Account (NAA) credentials in Microsoft Configuration Manager. This may indicate a compromised account.

## Goal

An attacker may extract plaintext credentials of the Network Access Account (NAA) from an SCCM environment to access resources and lateral movement within the network.

## Response

Verify the activity with the performing user. Review related logs (e.g., Active Directory, SCCM logs) to identify the source of the modification and associated accounts. Look for unusual logins using the Network Access Account (NAA), on systems or at times that deviate from normal patterns. Looking for signs of credential extraction, such as tools or scripts.

## Variation 1: Suspicious extraction of NAA Account Credentials in Microsoft Configuration Manager

Name: Suspicious extraction of NAA Account Credentials in Microsoft Configuration Manager
Severity: Medium
