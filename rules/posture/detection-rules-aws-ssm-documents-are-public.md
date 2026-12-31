# AWS SSM documents are public
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_SSM_DOCUMENT
Clouds: AWS
FID: 60000757
FType: AWS SSM documents are public
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ssm-documents-are-public

## Description

Public AWS Systems Manager (SSM) documents expose sensitive information and processes, increasing the risk of unauthorized access and data breaches. These documents, accessible to any AWS account, can reveal internal configurations and operational details, potentially leading to lateral movement within your environment. SSM documents store automation scripts and configurations. Making them public removes access controls, enabling any entity with an AWS account to download and execute these documents. Attackers could exploit publicly available documents to gain unauthorized access to resources, exfiltrate data, or disrupt operations. The impact of this misconfiguration includes data exposure, unauthorized access to resources, and potential operational disruptions. Restricting access to SSM documents protects sensitive information and maintains the integrity and confidentiality of your AWS environment. Limiting access ensures only authorized accounts can interact with these documents. Implement strong access controls on SSM documents. Ensure documents are shared only with specific, trusted AWS accounts based on a need-to-know basis. Regularly review the access permissions of your SSM documents and revoke access for accounts that no longer require it. Utilize AWS Identity and Access Management (IAM) roles and policies to enforce least privilege.

## Remediation

Manual steps: AWS SSM Document - Manual remediation steps: To make an SSM document private follow the steps mentioned in below URL: Go to the AWS console Systems Manager Dashboard. If the AWS Systems Manager home page opens first, choose the menu icon to open the navigation pane, and then choose Documents in the navigation pane. In the documents list, choose the document you want to stop sharing, and then choose details. On the Permissions tab, verify that you're the document owner. Only a document owner can stop sharing a document. Choose Edit. Select Private option, and enter AWS accountId only with which this document can be shared(leave it blank if not willing to share now). Choose Save
