# Azure AKS cluster HTTP application routing enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KUBERNETES_CLUSTER
Clouds: AZURE
FID: 60000280
FType: Azure AKS cluster HTTP application routing enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-aks-cluster-http-application-routing-enabled

## Description

Azure Kubernetes Service (AKS) clusters with HTTP application routing enabled present a significant security risk. This configuration creates publicly accessible DNS names for application endpoints, increasing the attack surface and potentially exposing applications to unauthorized access. The HTTP application routing add-on simplifies application access by configuring an Ingress controller and automatically generating public DNS names. However, this convenience comes at the cost of increased security risks. Untrusted IPs can easily access applications deployed to the cluster without proper authentication or authorization mechanisms, leading to data breaches or service disruptions. Enabling HTTP application routing without sufficient security controls exposes applications to various attacks, including unauthorized data access, denial-of-service attacks, and potential compromise of the entire AKS cluster. Maintaining a secure environment requires limiting public exposure of applications and implementing robust authentication and authorization mechanisms. To mitigate this risk, disable the HTTP application routing add-on in your AKS clusters. Instead, employ secure methods for application access, such as using a dedicated load balancer with appropriate network security group rules and implementing robust authentication mechanisms like certificates or OAuth. Regularly review and update your network security configurations to further enhance the security posture of your AKS clusters.

## Remediation

To disable the legacy HTTP application routing and the managed Web App Routing (Application routing add-on) for your AKS cluster, follow the below URLs: For legacy HTTP application routing: https://learn.microsoft.com/en-us/azure/aks/http-application-routing#remove-http-routing For Web App Routing (Application routing add-on): https://learn.microsoft.com/en-us/azure/aks/app-routing#remove-the-application-routing-add-on
