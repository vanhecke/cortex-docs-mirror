# Azure Machine Learning workspace not enforced with Managed Virtual Network Isolation
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MACHINE_LEARNING_WORKSPACE
Clouds: AZURE
FID: 60001463
FType: Azure Machine Learning workspace not enforced with Managed Virtual Network Isolation
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-machine-learning-workspace-not-enforced-with-managed-virtual-network-isolation

## Description

Azure Machine Learning workspaces lacking Managed Virtual Network Isolation are susceptible to unauthorized access and data breaches. Azure Machine Learning workspaces, by default, might not be isolated within a managed virtual network. This misconfiguration exposes the workspace and its resources to untrusted IPs and external threats. Attackers could exploit this lack of isolation to gain unauthorized access, leading to data exfiltration, modification, or deletion. The impact of this misconfiguration includes potential data breaches, compliance violations, and disruption of services. Enforcing Managed Virtual Network Isolation is crucial for limiting the attack surface and maintaining data confidentiality, integrity, and availability. It ensures that only authorized networks can access the workspace resources. To mitigate this risk, configure Managed Virtual Network Isolation for all Azure Machine Learning workspaces. Restrict network access to only trusted IP addresses and monitor network traffic for suspicious activity. Regularly review and update network security rules to maintain a secure environment.

## Remediation

Manual steps: Azure Machine Learning Workspace - Manual remediation steps: Note: To update an existing Azure Machine Learning workspace to use a managed virtual network, you first need to delete all its compute resources, including compute instances, compute clusters, and managed online endpoints. Log in to Azure Portal and search for 'Azure Machine Learning' Select 'Azure Machine Learning' Select the reported Azure Machine Learning Workspace Under 'Settings' go to 'Networking' section At the top, select the 'Workspace managed outbound access' tab Choose either 'Allow Internet Outbound' or 'Allow Only Approved Outbound' based on your needs Configure the workspace outbound rules according to your requirements Click on 'Save'
