# Azure Container Registry does not use a dedicated resource group
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_REGISTRY
Clouds: AZURE
FID: 60000251
FType: Azure Container Registry does not use a dedicated resource group
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-container-registry-does-not-use-a-dedicated-resource-group

## Description

Azure Container Registry (ACR) residing within resource groups containing other resources face accidental deletion risks. This misconfiguration increases the likelihood of data loss and service disruption. Azure Container Registry resources should be deployed in dedicated resource groups. Sharing a resource group with other resources increases the risk of accidental deletion; deleting the shared resource group would remove the ACR and all its container images. An attacker could exploit this by gaining control of a resource within the shared resource group and subsequently deleting the ACR. The impact of this misconfiguration is the potential loss of all container images stored in the affected ACR. Maintaining a dedicated resource group for each ACR isolates it from other resources, preventing accidental deletion and minimizing the impact of potential attacks. This practice improves operational resilience and reduces the risk of significant service disruptions. To mitigate this risk, ensure each Azure Container Registry is deployed in its own dedicated resource group. Regularly review resource group memberships to identify and rectify any ACRs sharing resource groups with other resources. Implement strong access controls to prevent unauthorized deletion of resource groups.

## Remediation

Manual steps: Container Registry - Manual remediation steps: To remediate this alert, move all non-ACR resources to another resource group. To move resources to another resource group follow below URL: https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription
