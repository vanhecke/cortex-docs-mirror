# Azure Machine learning workspace configured with high business impact data have unrestricted network access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MACHINE_LEARNING_WORKSPACE
Clouds: AZURE
FID: 60000953
FType: Azure Machine learning workspace configured with high business impact data have unrestricted network access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-machine-learning-workspace-configured-with-high-business-impact-data-have-unrestricted

## Description

Azure Machine Learning workspaces containing high business impact data with unrestricted network access pose a significant data breach risk. Publicly accessible workspaces allow unauthorized access to sensitive data via their public IP address. These workspaces, often misconfigured with open network access, are vulnerable to attacks exploiting this lack of restriction. Attackers can easily access sensitive data, leading to data breaches, financial loss, and reputational damage. Untrusted IPs can freely interact with the workspace. Data breaches from this misconfiguration can result in severe financial penalties, regulatory fines, and loss of customer trust. Restricting network access to only authorized IPs protects sensitive data and maintains compliance. Implement network restrictions by configuring Network Security Groups (NSGs) to allow only trusted IP addresses. Regularly review and update the allowed IP list. Consider using private endpoints to further enhance security by isolating the workspace from the public internet.

## Remediation

To restirct internet IP ranges on your existing Machine learning workspace, follow the below URL: https://learn.microsoft.com/en-us/azure/machine-learning/how-to-configure-private-link?view=azureml-api-2&tabs=azure-portal#enable-public-access-only-from-internet-ip-ranges-preview
