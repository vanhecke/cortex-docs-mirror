# Azure AKS cluster Azure CNI networking not enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KUBERNETES_CLUSTER
Clouds: AZURE
FID: 60000283
FType: Azure AKS cluster Azure CNI networking not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-aks-cluster-azure-cni-networking-not-enabled

## Description

Azure Kubernetes Service (AKS) clusters lacking Azure CNI networking are susceptible to significant security risks and operational limitations. This misconfiguration exposes pods to untrusted networks and hinders secure communication with Azure services. Azure CNI offers enhanced security and connectivity compared to the default kubenet. Without Azure CNI, pods are assigned IPs from the Kubernetes service range, restricting direct communication with the virtual network and Azure services. This lack of integration makes pods vulnerable to attacks originating from the underlying virtual network and limits the use of advanced network security features like Network Policies and service endpoints. Untrusted network access can lead to data breaches and compromise of cluster resources. The impact of this misconfiguration includes impaired communication between pods and external services, hindering application functionality. Secure access to Azure services is lost, potentially disrupting operations and increasing the attack surface. Furthermore, the absence of Azure CNI prevents the implementation of robust network security measures, leaving the cluster vulnerable to various threats. Implementing Azure CNI is crucial for isolating AKS workloads, securing communication, and enabling advanced networking features. To remediate this, enable the Azure CNI plugin during AKS cluster creation or upgrade. Verify the network configuration to ensure pods receive IPs from the virtual network subnet, enabling secure communication with other virtual network resources and Azure services. Leverage Network Policies for granular control over pod-to-pod communication and utilize service endpoints for secure access to Azure services.

## Remediation

Manual steps: Azure Kubernetes Cluster - Manual remediation steps: To create a new AKS cluster with the Azure CNI network plugin enabled, follow the below URL: https://learn.microsoft.com/en-us/azure/aks/configure-azure-cni
