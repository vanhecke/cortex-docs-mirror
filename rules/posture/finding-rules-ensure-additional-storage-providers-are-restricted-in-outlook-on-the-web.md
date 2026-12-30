# Ensure additional storage providers are restricted in Outlook on the web

ID: posture/finding-rules-ensure-additional-storage-providers-are-restricted-in-outlook-on-the-web
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Restrict unauthorized storage services in Outlook on the web to ensure only approved providers are used, enhancing data security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Restrict additional storage providers are restricted using PowerShell: Connect to Exchange Online using Connect-ExchangeOnline. Run the following PowerShell command:Set-OwaMailboxPolicy-Identity OwaMailboxPolicy-Default-AdditionalStorageProvidersAvailable $false Run the following Powershell command to verify that the value is now False:Get-OwaMailboxPolicy Format-Table Name, AdditionalStorageProvidersAvailable
