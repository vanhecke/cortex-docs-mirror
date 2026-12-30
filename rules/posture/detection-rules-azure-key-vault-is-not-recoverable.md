# Azure Key Vault is not recoverable

ID: posture/detection-rules-azure-key-vault-is-not-recoverable
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Key Vaults lacking recovery settings present a significant security risk. Accidental deletion of a Key Vault, containing sensitive cryptographic keys and secrets, can lead to immediate data loss and service disruption. Azure Key Vaults provide services for storing and managing cryptographic keys, secrets, and certificates. Disabling the "Do Not Purge" and "Soft Delete" settings removes the ability to recover accidentally deleted Key Vault objects. This misconfiguration exposes organizations to data breaches, service outages, and potentially complete loss of encryption capabilities, significantly impacting security functions. Attackers could exploit this to gain unauthorized access to sensitive data or disrupt critical services. The impact of this misconfiguration is severe, ranging from data loss and service unavailability to complete compromise of security posture. Enabling "Do Not Purge" and "Soft Delete" allows for recovery from accidental deletions, minimizing the impact of human error or malicious activity. This ensures business continuity and maintains data integrity and confidentiality. To mitigate this risk, ensure both "Do Not Purge" and "Soft Delete" are enabled for all Azure Key Vaults. Regularly review and audit these settings to prevent accidental changes. Implement strong access controls to restrict who can modify Key Vault settings and enforce a robust change management process. Monitor Key Vault activity for suspicious actions, particularly deletions.

## Response

Manual steps: Azure Key Vault - Manual remediation steps: Log in to the Azure Portal Go to Key vaults service Navigate to reported Azure Key Vault In the left-hand menu, under 'Settings', select 'Properties' Ensure 'Soft-delete' is enabled Set 'Purge protection' to 'Enable Purge Protection' Click 'Save'
