# Sensitive machine learning data exposure risk due to publicly exposed Azure Storage account containing sensitive high business impact machine learning data
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001351
FType: Sensitive machine learning data exposure risk due to publicly exposed Azure Storage account containing sensitive high business impact machine learning data
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-machine-learning-data-exposure-risk-due-to-publicly-exposed-azure-storage-account

## Description

Publicly accessible Azure storage accounts containing sensitive machine learning data pose a significant risk of data exposure and potential system compromise. Attackers could exploit this vulnerability to gain unauthorized access to high-business-impact machine learning job logs and other artifacts. This could lead to intellectual property theft, data breaches, and reputational damage. Malicious actors might discover and exploit misconfigured storage accounts lacking appropriate access controls. They could then download sensitive machine learning data, potentially using this information for further attacks targeting the related workspace or to gain competitive advantage. The resulting data breach could have severe financial and legal consequences. Mitigate this risk by implementing robust access control measures for all Azure storage accounts. Ensure that only authorized users and applications have 'read' and 'write' permissions to sensitive data. Regularly review and update access control lists (ACLs) to maintain the principle of least privilege. Employ strong authentication mechanisms and encryption to further protect the data at rest and in transit. Immediately restrict public access to the affected storage account. Implement and enforce a least privilege access control policy. Regularly audit storage account configurations and permissions to proactively identify and address any misconfigurations or vulnerabilities.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to 'Storage Accounts' dashboard Select the reported storage account Under 'Data storage' section, Select 'Containers' Select the blob container you need to modify Click on 'Change access level' Set 'Public access level' to 'Private (no anonymous access)' Click on 'OK' [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly place
