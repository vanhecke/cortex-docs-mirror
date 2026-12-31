# Azure AKS enable role-based access control (RBAC) not enforced
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KUBERNETES_CLUSTER
Clouds: AZURE
FID: 60000281
FType: Azure AKS enable role-based access control (RBAC) not enforced
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-aks-enable-role-based-access-control-rbac-not-enforced

## Description

Azure Kubernetes Service (AKS) clusters lacking enforced Role-Based Access Control (RBAC) pose a significant security risk. Unauthorized access and actions within the cluster can result from this misconfiguration. AKS RBAC allows granular control over user and group permissions within the cluster. Disabling or not properly configuring RBAC leaves the entire AKS cluster vulnerable to malicious actors. Attackers could potentially deploy unauthorized workloads, steal sensitive data, or disrupt services without restriction. This lack of control undermines the security posture of the entire application environment. The impact of this misconfiguration could be severe, ranging from data breaches and service disruptions to complete compromise of the AKS cluster. Enforcing RBAC is critical for limiting the blast radius of any potential compromise and ensuring that only authorized users and entities can perform specific actions within the AKS environment. This principle of least privilege strengthens overall security. To mitigate this risk, ensure RBAC is enabled and configured correctly on all AKS clusters. Define roles and assign them to users and groups with appropriate 'get', 'list', 'create', 'update', 'delete' permissions based on the principle of least privilege. Regularly review and update RBAC configurations to maintain optimal security and address any potential changes in access requirements. Restrict access to the Kubernetes API server to trusted IPs only.

## Remediation

Manual steps: Azure Kubernetes Cluster - Manual remediation steps: To create a new AKS cluster with RBAC enabled, follow the below URL: https://learn.microsoft.com/en-us/azure/aks/manage-azure-rbac#create-a-new-cluster-using-azure-rbac-and-managed-azure-ad-integration
