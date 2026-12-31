# Azure Virtual Machines are not utilising Managed Disks
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60000497
FType: Azure Virtual Machines are not utilising Managed Disks
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-machines-are-not-utilising-managed-disks

## Description

Azure Virtual Machines (VMs) utilizing unmanaged disks are susceptible to data breaches and operational disruptions. Unmanaged disks lack the inherent security and resilience features of managed disks. Azure VMs rely on storage accounts for disk persistence. Unmanaged disks stored in storage accounts are not automatically encrypted, increasing the risk of data exposure if the storage account is compromised. They also lack the automated management and failover capabilities of managed disks, leading to potential downtime and data loss in the event of hardware failure or storage account issues. An attacker gaining access to the storage account could potentially exfiltrate sensitive data stored on these unmanaged disks. The impact of this misconfiguration includes increased data breach risk, potential downtime, higher storage costs, and diminished operational resilience. Migrating to managed disks enhances security through built-in encryption, improves reliability through Microsoft's proactive management, and often reduces overall storage costs. To mitigate this risk, ensure all Azure VMs use managed disks. This involves migrating existing VMs from unmanaged disks to managed disks. Regularly audit VM configurations to identify and remediate any instances of unmanaged disk usage.

## Remediation

Manual steps: Azure Virtual Machine - Manual remediation steps: Log in to the Azure Portal Select 'Virtual Machines' from the left pane Select the reported virtual machine Select 'Disks' under 'Settings' Click on 'Migrate to managed disks' Select 'Migrate'
