# Azure Container Registry with local admin account enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_REGISTRY
Clouds: AZURE
FID: 60001522
FType: Azure Container Registry with local admin account enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-container-registry-with-local-admin-account-enabled

## Description

Azure Container Registries configured with an enabled local admin account pose a significant security misconfiguration, bypassing centralized identity management and increasing the risk of unauthorized access. An Azure Container Registry with its local admin account enabled allows direct access using a static username and password, bypassing the robust security controls of Microsoft Entra ID. This misconfiguration introduces a single point of failure where compromised credentials can grant an attacker full control over container image management. Attackers could exploit this by brute-forcing simple passwords or using leaked credentials to push malicious images, leading to supply chain attacks or exfiltrating proprietary data. The impact of this misconfiguration can range from unauthorized access and data breaches to the deployment of compromised container images into production environments. Disabling the local admin account is a fundamental security best practice, ensuring all authentication flows through Microsoft Entra ID. This centralizes identity management, enables granular access control through RBAC, and facilitates comprehensive auditing, significantly reducing the attack surface. To mitigate this risk, it is essential to disable the local admin account for all Azure Container Registries. Enforce authentication exclusively through Microsoft Entra ID, leveraging its advanced security features like multi-factor authentication and conditional access. Implement least privilege principles by assigning specific roles to users and service principals, ensuring only necessary permissions are granted for registry operations.

## Remediation

Manual steps: Container Registry - Manual remediation steps: Log in to your Azure portal Navigate to 'Container registries' Select the reported Container Registry Under 'Settings' select 'Access Keys' Ensure that the 'Admin user' box is unchecked
