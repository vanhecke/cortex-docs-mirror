# Azure Machine Learning compute instance not configured inside virtual network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MACHINE_LEARNING_COMPUTE
Clouds: AZURE
FID: 60001460
FType: Azure Machine Learning compute instance not configured inside virtual network
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-machine-learning-compute-instance-not-configured-inside-virtual-network

## Description

Azure Machine Learning compute instances deployed outside a virtual network are exposed to external threats, increasing the risk of unauthorized access and data breaches. Azure Machine Learning compute instances, by default, can be accessed publicly if not within a virtual network. This misconfiguration allows untrusted IPs direct access, bypassing network security controls. Attackers could exploit this to gain unauthorized access to sensitive data and resources, potentially leading to data exfiltration or malicious code execution. The impact of this misconfiguration includes data breaches, service disruptions, and significant financial losses due to remediation and potential legal repercussions. Deploying compute instances within a virtual network provides a crucial layer of security by isolating them from the public internet and limiting access to only trusted internal resources. To mitigate this risk, always deploy Azure Machine Learning compute instances within a virtual network. Configure network security groups (NSGs) to further restrict access based on specific IP addresses or virtual machine identities. Regularly review and update NSG rules to maintain a strong security posture.

## Remediation

Manual steps: Azure Machine Learning Compute - Manual remediation steps: Note: Configuring an existing Azure Machine Learning compute instance inside a Virtual Network without deleting and recreating it is not supported. To ensure security, it is recommended to set up the compute instance within a Virtual Network from the start. To create a new compute instance inside a Virtual Network: Log in to Azure Portal and search for 'Azure Machine Learning' Select 'Azure Machine Learning' Select the Azure Machine Learning Workspace that the reported compute instance is associated with On the 'Overview' page, click the 'Studio web URL' link to log in to Azure ML Studio A new tab will open for Azure ML Studio In the left panel, under 'Manage' section, click on the 'Compute' Click 'New' to create a new compute instance In the 'Security' tab, under the 'Virtual network' section, enable the 'Enable virtual network' to configure it within a Virtual network Select 'Review + Create' to create the compute instance
