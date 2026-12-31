# Azure Virtual machine scale sets are not utilising Managed Disks
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE_SCALE_SET
Clouds: AZURE
FID: 60000494
FType: Azure Virtual machine scale sets are not utilising Managed Disks
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-machine-scale-sets-are-not-utilising-managed-disks

## Description

Azure Virtual Machine scale sets not leveraging managed disks represent a significant security and operational misconfiguration. Using unmanaged disks increases the risk of data breaches and operational disruptions. Azure Virtual Machine scale sets rely on storage for their operating system and data. Unmanaged disks, unlike managed disks, lack built-in encryption and automated lifecycle management. This leaves the Virtual Machines vulnerable to data exfiltration if the underlying storage is compromised, and increases operational complexity. Failure of the underlying storage could lead to data loss or VM unavailability. The impact of this misconfiguration includes increased security risks due to lack of encryption, higher operational costs, and potential for service disruption. Adopting managed disks provides inherent encryption, improved resilience against storage failures, and streamlined management. This strengthens the security posture and improves operational efficiency. To remediate this, ensure all Azure Virtual Machine scale sets utilize managed disks. This involves migrating existing Virtual Machine scale sets using unmanaged disks to managed disks. Regularly review and audit your Virtual Machine scale sets to maintain compliance and prevent future misconfigurations.

## Remediation

Manual steps: Azure Virtual Machine Scale Set - Manual remediation steps: Currently migrating Virtual machine scale sets VHD disks to Azure Managed Disks is not available. It is recommended that all new future scale sets be deployed with managed disks. Follow steps given in the URL to create new Virtual machine Scale sets, https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/quick-create-portal
