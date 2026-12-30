# Azure Virtual Desktop disk encryption not configured with Customer Managed Key (CMK)

ID: posture/detection-rules-azure-virtual-desktop-disk-encryption-not-configured-with-customer-managed-key-cmk
Severity: Medium
Type: Detection
MITRE: T1486 (T1486) (T1486)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Virtual Desktops lacking Customer Managed Key (CMK) disk encryption present a significant security risk. Failure to utilize CMKs leaves data vulnerable to unauthorized access if Microsoft's key management is compromised. Azure Virtual Desktop utilizes disk encryption for data protection at rest. However, relying on Microsoft-managed keys instead of CMKs limits organizational control over encryption key lifecycle management. Attackers gaining access to Microsoft-managed keys could decrypt and exfiltrate sensitive data stored on Virtual Machine disks. The impact of this misconfiguration is potential data breaches, regulatory non-compliance, and reputational damage. Using CMKs provides stronger control over encryption keys, minimizing the risk of unauthorized access and data loss, aligning with security best practices and regulatory requirements. To mitigate this risk, configure all Azure Virtual Desktops to use Customer Managed Keys (CMKs) for disk encryption. Regularly rotate CMKs and strictly control access to them through robust key management practices. Ensure proper key vault configuration and monitoring for any unauthorized access attempts.

## Response

Manual steps: Azure Virtual Machine - Manual remediation steps: Note: To enable disk encryption on any disks attached to a VM, you must first stop the VM. Log in to Azure Portal and search for 'Disks'. Select 'Disks'. Select the reported disk. Under 'Settings' select 'Encryption'. For 'Key management', select 'Customer-managed key' from drop-down list. For the disk encryption set, select an existing one. If none are available, create a new disk encryption set. Click on 'Save'.
