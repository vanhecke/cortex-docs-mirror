# Azure disk is unattached and is encrypted with the default encryption key instead of ADE/CMK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_DISK
Clouds: AZURE
FID: 60000369
FType: Azure disk is unattached and is encrypted with the default encryption key instead of ADE/CMK
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-disk-is-unattached-and-is-encrypted-with-the-default-encryption-key-instead-of-ade-cmk

## Description

Unattached Azure disks encrypted with default keys present a significant security risk. These disks, while encrypted, utilize platform-managed keys, offering less control and potentially hindering compliance requirements. Azure's default Server-Side Encryption (SSE) with platform-managed keys protects data at rest. However, relying solely on this method leaves encryption keys under Microsoft's control. Attackers gaining unauthorized access to Microsoft's infrastructure could potentially compromise these keys, decrypting sensitive data on unattached disks. Unattached disks are particularly vulnerable as they are not actively monitored within a running Virtual Machine's security context. The impact of this misconfiguration is the potential exposure of sensitive data stored on the unattached disks. Using Azure Disk Encryption (ADE) or Customer Managed Keys (CMK) provides stronger security posture by giving you direct control over encryption keys. This reduces the attack surface and ensures compliance with data protection regulations. To mitigate this, enforce the use of either 'SSE with PMK+ADE' or 'SSE with CMK' for all Azure disks. Regularly scan for unattached disks and ensure they adhere to the defined encryption policy. Implement robust key management practices and adhere to least privilege principles to minimize the impact of potential compromises.

## Remediation

Manual steps: Azure Disk - Manual remediation steps: If data stored in the disk is no longer useful, refer to Azure documentation to delete unattached data disks at: API: https://docs.microsoft.com/en-us/rest/api/compute/disks/delete CLI: https://docs.microsoft.com/en-us/cli/azure/disk?view=azure-cli-latest#az-disk-delete If data stored in the disk is important, To enable SSE with Azure Disk Encryption [SSE with PMK+ADE] disk needs to be attached to VM. Follow https://docs.microsoft.com/en-us/azure/security/azure-security-disk-encryption-prerequisites based VM the data disk is assigned. Once encryption is done, Un-attach the disk form the VM using azure portal / CLI. To enable SSE with Customer Managed Key [SSE with CMK], Follow https://docs.microsoft.com/en-us/azure/virtual-machines/disks-enable-customer-managed-keys-portal?toc=/azure/virtual-machines/linux/toc.json&bc=/azure/virtual-machines/linux/breadcrumb/toc.json#enable-on-an-existing-disk
