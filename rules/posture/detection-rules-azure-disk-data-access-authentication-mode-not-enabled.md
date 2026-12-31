# Azure disk data access authentication mode not enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_DISK
Clouds: AZURE
FID: 60001498
FType: Azure disk data access authentication mode not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-disk-data-access-authentication-mode-not-enabled

## Description

Azure Virtual Machine disks with disabled data access authentication mode present a significant security risk. Disabling this feature allows unauthorized users to generate Shared Access Signatures (SAS) tokens, bypassing identity-based access controls and potentially exporting disk data without permission. The Azure Disk service's data access authentication mode controls access to Virtual Machine disks. Disabling it removes the requirement for Azure Entra ID authorization when uploading or exporting disks. This misconfiguration enables attackers to gain unauthorized access to sensitive data stored on the disks, potentially leading to data breaches or ransomware attacks. The impact of this misconfiguration is unauthorized access to sensitive data stored on Azure Virtual Machine disks. Data breaches could result in significant financial losses, reputational damage, and regulatory penalties. Enabling this mode ensures only authorized users with the appropriate 'Data Operator for Managed Disk' role in Azure Entra ID can access disk data, strengthening security. To mitigate this risk, enable data access authentication mode for all Azure Virtual Machine disks. Ensure only authorized users with the necessary 'Data Operator for Managed Disk' role have access. Regularly review and update access controls to maintain a strong security posture. Monitor for any unusual activity related to disk access.

## Remediation

Manual steps: Azure Disk - Manual remediation steps: Note: To enable data access authentication mode on disks attached to a VM, you must first stop the VM and detach the disk. Log in to Azure Portal and search for 'Disks' Select 'Disks' Select the reported disk Under 'Settings' select 'Disk Export' Check the 'Enable data access authentication mode' under 'Data access authentication mode' Click on 'Save' Re-attach the disk to the virtual machine, and restart it
