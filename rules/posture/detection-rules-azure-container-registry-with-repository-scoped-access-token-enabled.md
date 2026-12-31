# Azure Container Registry with repository scoped access token enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_REGISTRY
Clouds: AZURE
FID: 60001507
FType: Azure container registry with repository scoped access token enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-container-registry-with-repository-scoped-access-token-enabled

## Description

Azure Container Registries configured with repository-scoped access tokens introduce a security misconfiguration by allowing decentralized local authentication methods that can bypass centralized identity and access management controls. Azure Container Registry's repository-scoped access tokens are a local authentication mechanism designed for granular access. When enabled, these tokens can be used directly for authentication, circumventing the robust security benefits of Microsoft Entra ID. A compromised or poorly managed token could grant an attacker direct access to specific repositories, enabling unauthorized pulling or pushing of container images, potentially leading to supply chain compromises or deployment of malicious code. The misconfiguration of allowing repository-scoped access tokens increases the attack surface, potentially leading to unauthorized access to critical container images. This can result in data breaches, integrity compromises, or the deployment of unapproved software. Disabling these local tokens ensures that all access is routed through Microsoft Entra ID, providing centralized control, stronger authentication policies, and enhanced auditability for all registry operations. To mitigate this misconfiguration, disable repository-scoped access tokens for all Azure Container Registries. Additionally, ensure that other local authentication methods, such as the admin user account and anonymous pull access, are also disabled. This practice mandates that all authentication to the container registry relies exclusively on Microsoft Entra ID identities, significantly bolstering security posture and compliance.

## Remediation

Manual steps: Container Registry - Manual remediation steps: Log in to your Azure portal Navigate to 'Container registries' Select the reported Container Registry Under 'Repository permissions' select 'Tokens' Click on the active token and make it inactive by unchecking the 'Active status' Click on 'Save' Repeat step 5 & 6 for all the active tokens
