# Azure Container Instance is not configured with virtual network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_CONTAINER_INSTANCES_CONTAINER_GROUP
Clouds: AZURE
FID: 60000602
FType: Azure Container Instance is not configured with virtual network
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-container-instance-is-not-configured-with-virtual-network

## Description

Azure Container Instances (ACI) lacking virtual network configuration expose containers directly to the internet, creating a significant security risk. This misconfiguration allows untrusted IPs to access containers without proper network segmentation. ACI deployments should always utilize a virtual network. Without this, containers are publicly accessible, bypassing network security controls like firewalls and network access lists. Attackers could exploit this to gain unauthorized access, potentially leading to data breaches or container compromise. The impact of this misconfiguration includes increased attack surface and exposure to malicious actors. By leveraging a virtual network, organizations can enforce network policies, isolate containers from untrusted networks, and enhance overall security posture. This best practice minimizes the risk of unauthorized access and improves the security of ACI deployments. To remediate this, ensure all ACI deployments are configured within a virtual network. Restrict inbound and outbound network traffic using network security groups. Regularly review and update network configurations to maintain a strong security posture. Employ a robust security information and event management (SIEM) system to detect suspicious activity.

## Remediation

Manual steps: Azure Container Instances Container Group - Manual remediation steps: Virtual network can only be configured at the time of container instance creation. Hence, it is suggested to delete an existing container instance having not configured with virtual network and create a new container instance having virtual network configured with secure values. Note: Backup or migrate data from the container instance before deleting it. To create a Container Instance within a virtual network; follow below URL: https://docs.microsoft.com/en-us/azure/container-instances/container-instances-vnet To delete a reported Container instance; follow below URL: https://docs.microsoft.com/en-us/azure/container-instances/container-instances-quickstart-portal#clean-up-resources
