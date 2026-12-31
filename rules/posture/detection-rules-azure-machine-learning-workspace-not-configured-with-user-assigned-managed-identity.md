# Azure Machine Learning workspace not configured with user-assigned managed identity
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MACHINE_LEARNING_WORKSPACE
Clouds: AZURE
FID: 60001470
FType: Azure Machine Learning workspace not configured with user-assigned managed identity
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-machine-learning-workspace-not-configured-with-user-assigned-managed-identity

## Description

Azure Machine Learning workspaces lacking user-assigned managed identities present a security risk. Using only system-assigned identities limits control and increases the risk of access disruption upon workspace deletion. Azure Machine Learning workspaces rely on managed identities to access various resources. System-assigned identities, while convenient, are intrinsically linked to the workspace's lifecycle. Their deletion alongside the workspace disrupts access, hindering operations and potentially causing service outages. Untrusted applications accessing resources via the system-assigned identity pose a significant security threat. Failure to utilize user-assigned managed identities increases the impact of workspace deletion or compromise. Recovering access to linked resources becomes complex and time-consuming. A user-assigned identity allows independent management, enabling granular control and minimizing the blast radius of a security incident. Implement user-assigned managed identities for all Azure Machine Learning workspaces. Regularly review and update the permissions assigned to these identities. This ensures access control aligns with the principle of least privilege, minimizing the impact of potential misconfigurations and enhancing the security posture of your Azure environment.

## Remediation

Manual steps: Azure Machine Learning Workspace - Manual remediation steps: Method 1: Updating an Existing Workspace Once an Azure Machine Learning workspace is created with a System-Managed Identity, you cannot change it to use only a User-Assigned Managed Identity. You can update the workspace to use both System-Managed and User-Assigned Managed Identities. For detailed instructions on how to configure this, visit the following URL: https://learn.microsoft.com/en-us/azure/machine-learning/how-to-identity-based-service-authentication?view=azureml-api-2&tabs=cli#add-a-user-assigned-managed-identity-to-a-workspace-in-addition-to-a-system-assigned-identity or Method 2: Deleting the Existing Workspace and Creating a New Workspace To use only a User-Assigned Managed Identity, delete the existing workspace. Create a new Azure Machine Learning workspace. During the setup, select 'User Assigned Identity' under the 'Identity' tab to ensure it exclusively uses a User-Assigned Managed Identity from the start.
