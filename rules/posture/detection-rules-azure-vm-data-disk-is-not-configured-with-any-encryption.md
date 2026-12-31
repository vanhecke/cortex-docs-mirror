# Azure VM data disk is not configured with any encryption
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_DISK
Clouds: AZURE
FID: 60000725
FType: Azure VM data disk is not configured with any encryption
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-vm-data-disk-is-not-configured-with-any-encryption

## Description

Azure Virtual Machines with unencrypted data disks are susceptible to data breaches if compromised. This misconfiguration exposes sensitive data stored on these disks to unauthorized access. Azure managed disks offer Server-Side Encryption (SSE) with platform-managed keys by default. Disabling or not utilizing this default encryption leaves data disks vulnerable. Attackers gaining access to the Virtual Machine could directly access and exfiltrate sensitive information stored on unencrypted data disks, leading to data loss, regulatory violations, and reputational damage. The impact of this misconfiguration is significant data exposure and potential breaches. Default encryption, or using customer-managed keys, provides robust data protection at rest. Implementing these measures ensures data confidentiality even if the Virtual Machine is compromised, significantly reducing the risk of data loss or theft. To mitigate this, ensure all Azure Virtual Machine data disks leverage default SSE with platform-managed keys or are explicitly encrypted with customer-managed keys. Regularly audit disk encryption settings to identify and remediate any unencrypted disks.

## Remediation

Log in to the Azure Portal Navigate to 'Disks' Select the reported OS disk you want to modify Select 'Encryption' under 'Settings' Select 'Encryption Type' according to your encryption requirement. Click on 'Save'
