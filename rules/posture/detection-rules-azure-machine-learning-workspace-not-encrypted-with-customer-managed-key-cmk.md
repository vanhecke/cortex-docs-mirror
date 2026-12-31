# Azure Machine Learning workspace not encrypted with Customer Managed Key (CMK)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MACHINE_LEARNING_WORKSPACE
Clouds: AZURE
FID: 60001462
FType: Azure Machine Learning workspace not encrypted with Customer Managed Key (CMK)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-machine-learning-workspace-not-encrypted-with-customer-managed-key-cmk

## Description

Azure Machine Learning workspaces lacking Customer Managed Key (CMK) encryption present a significant security risk. Unencrypted workspaces rely on platform-managed keys, limiting control over key management and rotation. Azure Machine Learning workspaces store sensitive data, including model training data and experiment results. Using platform-managed keys instead of CMKs reduces organizational control over encryption keys. Attackers gaining unauthorized access to platform-managed keys could compromise sensitive data, leading to data breaches, regulatory violations, and reputational damage. The impact of this misconfiguration includes potential data breaches, non-compliance with data security regulations, and loss of control over sensitive information. Using CMKs enables organizations to manage encryption keys according to their security policies, facilitating key rotation and access control, ultimately reducing the risk of data compromise. To mitigate this, enforce the use of CMKs for all Azure Machine Learning workspaces. Regularly rotate CMKs and implement strong access control policies for CMK management, limiting access to authorized personnel only. Monitor for any unauthorized access attempts or changes to CMK configurations.

## Remediation

Note: Once a Azure Machine Learning workspace is deployed, you can't switch from Microsoft-managed keys to customer-managed keys. You'll need to delete and recreate the workspace with customer-managed keys enabled. Log in to Azure Portal and search for 'Azure Machine Learning' Select 'Azure Machine Learning' Select the reported Azure Machine Learning workspace Delete the workspace and then recreate it, ensuring you enable 'Encrypt data using a customer-managed key' under the 'Encryption' tab
