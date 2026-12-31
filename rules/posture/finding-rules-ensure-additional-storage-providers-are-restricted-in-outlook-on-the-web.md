# Ensure additional storage providers are restricted in Outlook on the web
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000323
FType: Additional storage providers are restricted in Outlook on the web is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-additional-storage-providers-are-restricted-in-outlook-on-the-web

## Description

Restrict unauthorized storage services in Outlook on the web to ensure only approved providers are used, enhancing data security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Restrict additional storage providers are restricted using PowerShell: Connect to Exchange Online using Connect-ExchangeOnline. Run the following PowerShell command:Set-OwaMailboxPolicy-Identity OwaMailboxPolicy-Default-AdditionalStorageProvidersAvailable $false Run the following Powershell command to verify that the value is now False:Get-OwaMailboxPolicy Format-Table Name, AdditionalStorageProvidersAvailable
