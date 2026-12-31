# Azure Container Registry with exports enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_REGISTRY
Clouds: AZURE
FID: 60001508
FType: Azure container registry with exports enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-container-registry-with-exports-enabled

## Description

Azure Container Registries configured with exports enabled present a misconfiguration risk by allowing unrestricted data movement out of the registry. This feature can lead to unauthorized data exfiltration, compromising the integrity and confidentiality of container images and associated artifacts. An Azure Container Registry with exports enabled permits data transfer using commands like 'acr import' or 'acr transfer'. This setting bypasses standard data plane access methods, increasing the risk of unauthorized data movement. Attackers could exploit this misconfiguration to exfiltrate sensitive container images or other stored artifacts, facilitating further malicious activities or intellectual property theft. The primary impact of this misconfiguration is potential data breaches, leading to severe financial penalties, reputational damage, and non-compliance with regulatory standards. Disabling export functionality ensures that data remains within controlled boundaries, accessible only through legitimate container image pull operations, thereby upholding data confidentiality and integrity. To mitigate this risk, it is strongly recommended to disable the export configuration for all Azure Container Registries. Regularly review registry settings to ensure that the export feature remains disabled, preventing any unauthorized external movement of container images and associated data.

## Remediation

Note: To remediate the alert, ensure the registry is on the Premium service tier, disable public network access to turn off exports (supported only for managed registries in Premium SKU), and use the provided az command as this setting cannot be changed through the UI. CLI command: az acr update --name ${entity} --allow-exports false --public-network-enabled false
