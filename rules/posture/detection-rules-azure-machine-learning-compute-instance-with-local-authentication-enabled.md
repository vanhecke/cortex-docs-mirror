# Azure Machine Learning compute instance with local authentication enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MACHINE_LEARNING_COMPUTE
Clouds: AZURE
FID: 60001461
FType: Azure Machine Learning compute instance with local authentication enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-machine-learning-compute-instance-with-local-authentication-enabled

## Description

Azure Machine Learning compute instances configured with local authentication present a significant security risk. Local authentication allows users to access the compute instance using local basic authentication, bypassing the security provided by Microsoft Entra ID. Azure Machine Learning compute instances utilize local authentication settings within their configuration. Disabling local authentication enforces authentication via Microsoft Entra ID, a more secure method. Failure to disable local authentication exposes the compute instance to unauthorized access and potential data breaches, as attackers could exploit weak or compromised local credentials. Compromised local accounts on Azure Machine Learning compute instances can lead to data exfiltration, unauthorized model training or deployment, and disruption of services. Using Microsoft Entra ID provides centralized identity management, multi-factor authentication capabilities, and enhanced auditability, improving overall security posture. To mitigate this misconfiguration, disable local authentication on all Azure Machine Learning compute instances. Enforce authentication exclusively through Microsoft Entra ID, requiring all users to authenticate via managed identities. Regularly review and audit user access permissions associated with Microsoft Entra ID to maintain a strong security posture.

## Remediation

Note: Disabling local authentication on an existing Azure Machine Learning compute instance without deleting and recreating it is not supported. The recommended approach to secure your compute instance is to set it up without local authentication from the beginning. To create a new compute instance without local authentication: Log in to Azure Portal and search for 'Azure Machine Learning' Select 'Azure Machine Learning' Select the Azure Machine Learning Workspace that the reported compute instance is associated with On the 'Overview' page, click the 'Studio web URL' link to log in to Azure ML Studio A new tab will open for Azure ML Studio In the left panel, under 'Manage' section, click on the 'Compute' Click 'New' to create a new compute instance In the 'Security' tab, under the 'Enable SSH access' section, leave the option disabled to turn off local authentication Select 'Review + Create' to create the compute instance
