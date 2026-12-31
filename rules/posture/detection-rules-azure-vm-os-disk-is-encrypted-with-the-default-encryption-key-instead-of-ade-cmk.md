# Azure VM OS disk is encrypted with the default encryption key instead of ADE/CMK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_DISK
Clouds: AZURE
FID: 60000231
FType: Azure VM OS disk is encrypted with the default encryption key instead of ADE/CMK
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-vm-os-disk-is-encrypted-with-the-default-encryption-key-instead-of-ade-cmk

## Description

Azure Virtual Machines using default encryption keys for OS disks are vulnerable to data breaches if the platform's key is compromised. This misconfiguration exposes sensitive data stored on the OS disk to unauthorized access. Azure's default encryption uses platform-managed keys (PMKs), offering limited control. Attackers compromising Microsoft's infrastructure could potentially decrypt these disks. Using Azure Disk Encryption (ADE) or Customer Managed Keys (CMKs) provides greater control and reduces this risk. Failure to implement ADE or CMK leaves the OS disk susceptible to data exfiltration and unauthorized access. The impact of this misconfiguration is the potential loss of sensitive data and a significant compromise of the Virtual Machine. Using ADE or CMKs enhances security by allowing organizations to manage encryption keys, fulfilling compliance requirements and improving control over sensitive data. This strengthens the security posture and limits the impact of potential breaches. To mitigate this, configure all Azure Virtual Machines to use either SSE with ADE or SSE with CMKs for OS disk encryption. Regularly review and audit encryption settings to ensure compliance and maintain strong security posture. Implement robust monitoring to detect unauthorized access attempts and promptly respond to any security alerts.

## Remediation

Manual steps: Azure Disk - Manual remediation steps: To enable SSE with Azure Disk Encryption [SSE with PMK+ADE], Follow https://docs.microsoft.com/en-us/azure/security/azure-security-disk-encryption-prerequisites based VM the data disk is assigned. To enable SSE with Customer Managed Key [SSE with CMK], Follow https://docs.microsoft.com/en-us/azure/virtual-machines/disks-enable-customer-managed-keys-portal
