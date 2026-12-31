# Azure Machine Learning workspace Storage account Datastore using Account key based authentication
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MACHINE_LEARNING_DATASTORES
Clouds: AZURE
FID: 60001471
FType: Azure Machine Learning workspace Storage account Datastore using Account key based authentication
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-machine-learning-workspace-storage-account-datastore-using-account-key-based-authentication

## Description

Azure Machine Learning workspaces using account key authentication for storage account datastores present a significant security risk. Account keys provide unrestricted access, enabling attackers to completely control the storage account's data if compromised. The service utilizes Azure Machine Learning's datastore feature to interact with storage accounts. Employing account keys for authentication bypasses granular access controls and time-limiting mechanisms. This misconfiguration exposes sensitive data to unauthorized access and potential data breaches or manipulation, leading to significant operational disruptions and compliance violations. The impact of this misconfiguration is total data compromise, including sensitive model training data and intellectual property. Restricting access using more granular mechanisms, such as SAS tokens, mitigates this risk. SAS tokens provide fine-grained control and time-bound access, limiting the scope and duration of potential damage from compromised credentials. To remediate this, implement SAS tokens for authenticating Azure Machine Learning datastores. Configure your workspaces to utilize SAS tokens with appropriately restricted permissions and expiration times. Regularly rotate these tokens to further minimize the impact of any potential compromise. This ensures that only authorized entities with the necessary permissions can access the data, reducing the attack surface and improving overall security.

## Remediation

Manual steps: Azure Machine Learning Datastores - Manual remediation steps: Log in to Azure Portal and search for 'Azure Machine Learning' Select 'Azure Machine Learning' Select the Azure Machine Learning Workspace that the reported Datastore is associated with On the 'Overview' page, click the 'Studio web URL' link to log in to Azure ML Studio A new tab will open for Azure ML Studio In the left panel, under 'Assets' section, click on the 'Data' Select the 'Datastores' tab at the top Click on the reported Datastore Click on the 'Update authentication' tab at the top A side panel will appear on the right, configure the 'Authentication type' as 'SAS token' and enter the token value Click 'Save'
