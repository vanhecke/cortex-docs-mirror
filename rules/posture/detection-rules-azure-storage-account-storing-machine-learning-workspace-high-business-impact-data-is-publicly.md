# Azure Storage Account storing Machine Learning workspace high business impact data is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000843
FType: Azure Storage Account storing Machine Learning workspace high business impact data is publicly accessible
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-storing-machine-learning-workspace-high-business-impact-data-is-publicly

## Description

Publicly accessible Azure Storage Accounts storing high-impact Machine Learning workspace data pose a significant security risk. Unauthorized access could lead to data breaches and compromise sensitive business information. These accounts, often used by default for uploading data to the workspace, store crucial artifacts like job logs. A misconfiguration allowing public access exposes this data, enabling attackers to gain unauthorized access to sensitive information and potentially exploit system vulnerabilities. This could result in data exfiltration, intellectual property theft, and reputational damage. The impact of this misconfiguration includes data breaches, regulatory fines, and loss of customer trust. Restricting access to only authorized services ensures data confidentiality and integrity, mitigating the risk of unauthorized access and data breaches. This best practice aligns with the principle of least privilege. To remediate, configure the Azure Storage Account to restrict access using appropriate network security rules, such as virtual network integration and private endpoints. Implement role-based access control ('RBAC') to grant access only to authorized services and users. Regularly review and audit access controls to ensure they remain effective.

## Remediation

To restirct Storage account access, refer the below URL: https://learn.microsoft.com/en-gb/azure/storage/blobs/anonymous-read-access-configure?tabs=portal
