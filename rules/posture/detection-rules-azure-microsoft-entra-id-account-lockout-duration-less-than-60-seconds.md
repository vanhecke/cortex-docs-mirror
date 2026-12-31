# Azure Microsoft Entra ID account lockout duration less than 60 seconds
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ACTIVE_DIRECTORY_GROUP_SETTINGS
Clouds: AZURE
FID: 60001497
FType: Azure Microsoft Entra ID account lockout duration less than 60 seconds
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-entra-id-account-lockout-duration-less-than-60-seconds

## Description

Microsoft Entra ID accounts with lockout durations less than 60 seconds are vulnerable to brute-force and password spray attacks. A short lockout period allows attackers to rapidly test numerous credentials, increasing the chance of unauthorized access. The Microsoft Entra ID account lockout setting controls the time an account remains locked after multiple failed login attempts. A misconfiguration, specifically a lockout duration under 60 seconds, significantly weakens security. Attackers can easily circumvent account lockout mechanisms by quickly retrying logins, potentially leading to account compromise and data breaches. Such a misconfiguration exposes the organization to unauthorized access, data exfiltration, and potential compliance violations. Maintaining a longer lockout duration (at least 60 seconds) introduces a significant delay for attackers, hindering their ability to conduct rapid credential testing. To mitigate this risk, ensure the account lockout duration in Microsoft Entra ID is set to at least 60 seconds. Regularly review and update this setting to maintain optimal security posture. Implement multi-factor authentication for added protection against brute-force attacks.

## Remediation

Log in to Azure Portal and search for 'Microsoft Entra ID' Select 'Microsoft Entra ID' Under Manage, select Security Under Manage, select Authentication methods Under Manage, select Password protection Set the 'Lockout duration in seconds' to 60 or higher Click 'Save'
