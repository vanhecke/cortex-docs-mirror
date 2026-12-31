# Azure AKS cluster configured with overly permissive API server access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KUBERNETES_CLUSTER
Clouds: AZURE
FID: 60000618
FType: Azure AKS cluster configured with overly permissive API server access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-aks-cluster-configured-with-overly-permissive-api-server-access

## Description

Overly permissive API server access in Azure AKS clusters allows unauthorized access, potentially leading to cluster compromise. The Azure Kubernetes Service (AKS) API server manages all cluster operations. By default, it accepts requests from any IP address. Untrusted IPs can exploit this misconfiguration to execute arbitrary commands, access sensitive data, or deploy malicious pods, resulting in a complete cluster takeover. Restricting API server access mitigates this risk. The impact of this misconfiguration is significant, potentially exposing the entire AKS cluster to unauthorized access and control. This compromises sensitive data, disrupts services, and could lead to data breaches or ransomware attacks. Restricting access to authorized IP ranges only ensures only legitimate requests are processed, strengthening the cluster's security posture. To remediate, explicitly define a whitelist of trusted IP addresses for API server access in your AKS cluster configuration. Regularly review and update this list, removing any outdated or unnecessary IPs. Implement strong network segmentation and consider using a dedicated, secure network for the AKS cluster.

## Remediation

To configure AKS cluster with defined IP address ranges to communicate with the API server; refer below URL: https://docs.microsoft.com/en-us/azure/aks/api-server-authorized-ip-ranges#update-disable-and-find-authorized-ip-ranges-using-azure-portal
