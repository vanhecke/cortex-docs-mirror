# Azure Storage account containing VHD OS disk is not encrypted with CMK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000560
FType: Azure Storage account containing VHD OS disk is not encrypted with CMK
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-containing-vhd-os-disk-is-not-encrypted-with-cmk

## Description

Azure Virtual Machines using OS disks stored in unencrypted Azure Storage accounts represent a significant security risk. Unencrypted storage leaves sensitive Virtual Machine data vulnerable to unauthorized access and data breaches if the storage account is compromised. Azure Storage accounts offer encryption using Microsoft-managed keys or Customer-Managed Keys (CMK). Using Microsoft-managed keys provides basic encryption, but Customer-Managed Keys offer enhanced control and compliance benefits. Failure to encrypt OS disks with CMK leaves them susceptible to data exfiltration, potentially leading to significant operational disruption, data loss, and regulatory fines. The impact of this misconfiguration includes potential unauthorized access to sensitive data residing on the Virtual Machine's OS disk. Using CMK provides stronger control over encryption keys, reducing the risk of data breaches and improving compliance posture. Centralized key management improves auditability and reduces the attack surface. To mitigate this, ensure all Azure Storage accounts containing Virtual Machine OS disks are encrypted with Customer-Managed Keys. Regularly audit storage account encryption settings and implement robust key management practices, including access control restrictions on the 'get' and 'delete' permissions for the CMK.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: Log in to Azure Portal Go to Storage accounts dashboard and Click on the reported storage account Under the Settings menu, click on Encryption Select Customer Managed Keys Choose 'Enter key URI' and Enter 'Key URI' OR Choose 'Select from Key Vault', Enter 'Key Vault' and 'Encryption Key' Click on 'Save'
