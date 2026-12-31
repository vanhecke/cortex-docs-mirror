# Azure Machine learning compute instance configured with public IP
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MACHINE_LEARNING_COMPUTE
Clouds: AZURE
FID: 60000985
FType: Azure Machine learning compute instance configured with public IP
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-machine-learning-compute-instance-configured-with-public-ip

## Description

Azure Machine Learning compute instances configured with public IPs present a significant security risk. Publicly accessible compute instances are vulnerable to unauthorized access and various cyberattacks. Azure Machine Learning compute instances are typically used for sensitive data processing and model training. Assigning a public IP address directly exposes these instances to the internet, bypassing any network security controls. Attackers can exploit this misconfiguration to gain unauthorized access, potentially leading to data breaches, service disruptions, and intellectual property theft. The impact of this misconfiguration could be severe, ranging from data loss and financial penalties to reputational damage and legal repercussions. Following the best practice of restricting public access protects sensitive data and maintains the integrity of the machine learning environment. Private networking ensures that only authorized users and systems can access the compute instance. To mitigate this risk, configure Azure Machine Learning compute instances within a virtual network and use private IP addresses. Employ network security groups (NSGs) to control inbound and outbound network traffic, restricting access only to necessary sources. Consider using Azure Bastion for secure remote access.

## Remediation

Manual steps: Azure Machine Learning Compute - Manual remediation steps: Note: Disabling a public IP address on an existing Azure Machine Learning compute instance is not supported without deleting and recreating the instance. To secure your instance, it's recommended to configure it without a public IP from the start. Additionally, to update an existing Azure Machine Learning workspace to use a managed virtual network, all compute resources (including compute instances, compute clusters, and managed online endpoints) must first be deleted. To create a new compute instance with no public IP: Log in to Azure Portal and search for 'Azure Machine Learning' Select 'Azure Machine Learning' Select the Azure Machine Learning Workspace that the reported compute instance is associated with Under 'Settings' go to 'Networking' section At the top, select the 'Workspace managed outbound access' tab Select either 'Allow Internet Outbound' or 'Allow Only Approved Outbound' based on your requirements, if one hasn't been chosen already Click on 'Save' On the 'Overview' page, click the 'Studio web URL' link to log in to Azure ML Studio A new tab will open for Azure ML Studio In the left panel, under 'Manage' section, click on the 'Compute' Click 'New' to create a new compute instance In the 'Security' tab, under the 'Virtual network' section, enable the 'No public IP' option to disable the public IP Select 'Review + Create' to create the compute instance
