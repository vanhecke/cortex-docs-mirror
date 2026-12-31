# Potential extraction of NAA Account Credentials in Microsoft Configuration Manager
Sev: Low
Tactic: Credential Access (TA0006); Stealth (TA0005)
Tech: Unsecured Credentials (T1552); Deobfuscate/Decode Files or Information (T1140); Credentials from Password Stores (T1555)
ReqData: Azure Audit Log; AzureAD; AzureAD Audit Log; Microsoft Graph Logs; Office 365 Audit; Okta; Okta Audit Log; Palo Alto Networks Firewall EAL Logs; Palo Alto Networks Firewall threat Logs; Palo Alto Networks Global Protect; Third-Party VPNs; Slack Audit Log; XDR Agent; XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Microsoft SCCM Analytics
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/potential-extraction-of-naa-account-credentials-in-microsoft-configuration-manager

## Description

Possible user attempt to deobfuscate Network Access Account (NAA) credentials in Microsoft Configuration Manager. This may indicate a compromised account.

## Attacker's goals

An attacker may extract plaintext credentials of the Network Access Account (NAA) from an SCCM environment to access resources and lateral movement within the network.

## Investigative actions

Verify the activity with the performing user. Review related logs (e.g., Active Directory, SCCM logs) to identify the source of the modification and associated accounts. Look for unusual logins using the Network Access Account (NAA), on systems or at times that deviate from normal patterns. Looking for signs of credential extraction, such as tools or scripts.

## Variations (fields that differ from the rule above)

### Suspicious extraction of NAA Account Credentials in Microsoft Configuration Manager
Sev: Medium
