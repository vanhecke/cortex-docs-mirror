# AWS IAM Access analyzer is not configured
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_ACCESS_ANALYZER
Clouds: AWS
FID: 60000665
FType: AWS IAM Access analyzer is not configured
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-access-analyzer-is-not-configured

## Description

An access analyzer is not configured to monitor external access to resources, increasing the risk of unintended data exposure and unauthorized access to your environment. The absence of an access analyzer across all regions prevents identification of resources, like storage buckets or identity roles, that are shared with external entities. Without this critical monitoring, misconfigurations in resource-based policies can go unnoticed, potentially granting unintended access. An attacker could exploit such access to compromise sensitive data or assume control over critical services. The misconfiguration of not enabling an access analyzer leads to a lack of visibility into resource sharing, increasing the risk of data breaches, compliance violations, and unauthorized resource modification. Configuring this analyzer is a best practice to proactively identify and mitigate policies that grant unintended external access, thereby safeguarding organizational data and maintaining security posture. To mitigate this misconfiguration, enable an access analyzer in every region where supported resources are utilized. Regularly review the analyzer's findings to identify resources shared with external entities. Promptly adjust resource-based policies to remove any unintended external access, ensuring that only authorized entities can interact with your critical assets.

## Remediation

Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to the IAM dashboard Go to 'Access analyzer', from the left panel Click on the 'Create analyzer' button On the Create analyzer page, enter the parameters as per your requirements. Click on the 'Create analyzer'
