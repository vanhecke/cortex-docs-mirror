# Azure Container Registry not encrypted with Customer Managed Key (CMK)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_REGISTRY
Clouds: AZURE
FID: 60001521
FType: Azure Container Registry not encrypted with Customer Managed Key (CMK)
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-container-registry-not-encrypted-with-customer-managed-key-cmk

## Description

A Container Registry not encrypted with Customer-Managed Keys (CMK) indicates a significant data security misconfiguration. Sensitive container images then rely on platform-managed encryption, which might not satisfy stringent organizational or regulatory compliance requirements. By default, data in Container Registries is encrypted with Microsoft-managed keys, offering a baseline level of security. However, this default configuration provides no direct control over the encryption key's lifecycle. Without CMK, an organization cannot enforce specific key management policies, potentially increasing the risk of non-compliance and making it challenging to meet data sovereignty or strict audit requirements. The impact of this misconfiguration includes potential failure to meet internal or external regulatory compliance standards, leading to fines or reputational damage. It also compromises the organization's ability to demonstrate full control over sensitive data at rest. Implementing CMK ensures that key rotation, access, and revocation are managed explicitly by the organization, enhancing overall data protection. To mitigate this misconfiguration, configure all Container Registries to use Customer-Managed Keys, stored within a dedicated key management service. Implement strong access controls, comprehensive auditing, and a regular key rotation schedule for the CMKs. This practice provides complete organizational control over encryption keys, aligning with best practices for data security.

## Remediation

Manual steps: Container Registry - Manual remediation steps: Note: CMK can only be enabled during the creation of a new Container Registry. Ensure the registry is on the Premium service tier, as CMK is only supported at this level. Create a new Container Registry Navigate to the Encryption tab during the creation process Select the option to enable Customer-Managed Key Fill in all other required details to complete the registry setup
