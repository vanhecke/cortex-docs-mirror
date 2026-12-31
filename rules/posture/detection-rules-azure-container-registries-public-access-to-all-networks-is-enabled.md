# Azure Container registries Public access to All networks is enabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_REGISTRY
Clouds: AZURE
FID: 60000540
FType: Azure Container registries Public access to All networks is enabled
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-container-registries-public-access-to-all-networks-is-enabled

## Description

Public network access enabled on Azure Container Registries allows unauthorized access to sensitive container images. This misconfiguration exposes the registry to attacks and data breaches. Azure Container Registry (ACR) offers settings to control network access. Enabling public network access exposes all stored container images to anyone on the internet. Attackers can download images, potentially containing sensitive code or data, leading to data exfiltration, unauthorized deployments, and supply chain attacks. The impact of this misconfiguration is severe. Compromised images could lead to malware distribution, data breaches, and significant service disruptions. Restricting network access is crucial for protecting sensitive container images and maintaining the integrity of the application deployment process. To mitigate this risk, restrict access to Azure Container Registries to only trusted IP addresses or virtual networks using the 'Network rules' settings within the Azure portal. Disable public network access completely if private access is sufficient. Regularly review and update allowed network access lists.

## Remediation

Manual steps: Container Registry - Manual remediation steps: Log in to the Azure portal Select 'All services' > 'Container Registries' Select the container registry you need to modify Select 'Networking' under 'Settings' Click on 'Public access' tab and select 'Selected networks' and provide the IPV4 address for which you want access to ACR or select 'Disabled' to disable Public access Click on 'Save' Note: 'Public access' setting can be toggled to 'Selected networks' or 'Disabled' state only with Premium SKU. For Standard and Basic SKU Public access setting cannot be updated and these resource will reamin accesiable to public.
