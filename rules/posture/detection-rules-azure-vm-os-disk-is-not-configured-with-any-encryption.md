# Azure VM OS disk is not configured with any encryption
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_DISK
Clouds: AZURE
FID: 60000724
FType: Azure VM OS disk is not configured with any encryption
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-vm-os-disk-is-not-configured-with-any-encryption

## Description

Azure Virtual Machines with unencrypted OS disks are susceptible to data breaches if compromised. Unencrypted OS disks lack protection against unauthorized access, potentially exposing sensitive data stored on the disk. Azure Managed Disks offer Server-Side Encryption with platform-managed keys (SSE with PMK) by default. Disabling or not utilizing this default encryption leaves the OS disk vulnerable to data theft or modification if the Virtual Machine is compromised. Attackers could gain unauthorized access to sensitive data and system configurations. A misconfiguration resulting in unencrypted OS disks exposes sensitive data and system configurations to unauthorized access. Maintaining default encryption provides a strong baseline defense against data breaches. Encryption safeguards data even if the Virtual Machine is compromised, minimizing the impact of a successful attack. To mitigate this risk, ensure all Azure Virtual Machine OS disks leverage the default SSE with PMK encryption. Regularly review and audit Virtual Machine configurations to verify encryption status. Consider implementing additional security controls, such as network segmentation and access controls, to further enhance security posture.

## Remediation

Log in to the Azure Portal Navigate to 'Disks' Select the reported OS disk you want to modify Select 'Encryption' under 'Settings' Select 'Encryption Type' according to your encryption requirement. Click on 'Save'
