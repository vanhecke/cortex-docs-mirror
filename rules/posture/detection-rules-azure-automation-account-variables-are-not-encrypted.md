# Azure Automation account variables are not encrypted
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_AUTOMATION_ACCOUNT
Clouds: AZURE
FID: 60000620
FType: Azure Automation account variables are not encrypted
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-automation-account-variables-are-not-encrypted

## Description

Azure Automation account variables lacking encryption pose a significant security risk. Unencrypted variables containing sensitive data, such as passwords or API keys, are directly exposed to unauthorized access within the Automation account. Azure Automation accounts offer the setting to encrypt variables during creation. Failing to enable encryption leaves sensitive data stored in plain text. Attackers gaining access to the Automation account could easily retrieve these unencrypted variables, leading to data breaches, account compromises, and potentially wider lateral movement within the environment. The impact of this misconfiguration could be severe, resulting in data theft, unauthorized access to resources, and disruption of operations. Encrypting variables ensures that even if an attacker compromises the Automation account, the sensitive data remains protected. This is a crucial security best practice for protecting sensitive information stored within Azure Automation. To mitigate this, explicitly enable encryption for all variables storing sensitive data when creating or modifying them in the Azure Automation account. Regularly review existing variables to identify and remediate any that lack encryption. Implement strong access control policies to limit access to the Automation account and its resources.

## Remediation

Log in to Azure portal Navigate to 'Automation Accounts' Click on the reported Automation Account Select 'Variables' under 'Shared Resources' from left panel NOTE: If you have Automation account variables storing sensitive data that are not already encrypted, then you will need to delete them and recreate them as encrypted variables. Delete the unencrypted variables and recreate them by setting the option 'Encrypted' as 'Yes'.
