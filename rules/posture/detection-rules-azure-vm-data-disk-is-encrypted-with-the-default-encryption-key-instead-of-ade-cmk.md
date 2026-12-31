# Azure VM data disk is encrypted with the default encryption key instead of ADE/CMK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_DISK
Clouds: AZURE
FID: 60000322
FType: Azure VM data disk is encrypted with the default encryption key instead of ADE/CMK
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-vm-data-disk-is-encrypted-with-the-default-encryption-key-instead-of-ade-cmk

## Description

Azure Virtual Machine data disks encrypted with the default platform-managed keys are vulnerable to data breaches if the platform is compromised. This misconfiguration leaves sensitive data susceptible to unauthorized access. Azure Virtual Machine data disks are encrypted by default using Server-Side Encryption with platform-managed keys (SSE with PMK). However, relying solely on PMKs presents a significant security risk. A compromise of Microsoft's key management infrastructure could expose all data encrypted with PMKs. Attackers gaining access to the platform could decrypt and exfiltrate sensitive data stored on these disks. The impact of this misconfiguration is severe, potentially leading to data loss, regulatory fines, and reputational damage. Using Azure Disk Encryption (ADE) or Customer Managed Keys (CMK) provides enhanced control and security. ADE leverages platform-managed keys but with added security measures, while CMK allows organizations to manage their own encryption keys, offering the strongest level of control and compliance. To mitigate this risk, encrypt all Virtual Machine data disks using either Azure Disk Encryption (ADE) or Customer Managed Keys (CMK). Regularly review and update encryption settings to ensure ongoing security and compliance.

## Remediation

To enable SSE with Azure Disk Encryption [SSE with PMK+ADE], Follow https://docs.microsoft.com/en-us/azure/security/azure-security-disk-encryption-prerequisites based VM the data disk is assigned. To enable SSE with Customer Managed Key [SSE with CMK], Follow https://docs.microsoft.com/en-us/azure/virtual-machines/disks-enable-customer-managed-keys-portal
