# AWS SageMaker notebook instance IAM policy overly permissive to all traffic
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000446
FType: AWS SageMaker notebook instance IAM policy overly permissive to all traffic
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sagemaker-notebook-instance-iam-policy-overly-permissive-to-all-traffic

## Description

Overly permissive IAM policies on AWS SageMaker notebook instances allow unauthorized access to sensitive data and resources. SageMaker notebook instances often contain sensitive training data and model artifacts. Unrestricted access enables attackers to potentially steal data, modify models, or even launch malicious code. SageMaker notebook instances rely on IAM policies to control access. A misconfigured policy granting full access or overly broad permissions, such as ‘*’, to the instance exposes it to attacks. Untrusted entities could exploit this to gain unauthorized access, leading to data breaches, service disruptions, or financial losses. The impact of this misconfiguration includes data exfiltration, unauthorized model manipulation, and potential compromise of the entire SageMaker environment. Restricting access to only necessary resources and users is crucial for maintaining data integrity and system security. Principle of least privilege should be implemented to minimize the attack surface. Mitigate this risk by implementing least privilege access control. Define granular IAM policies granting only the necessary and other specific permissions required by the notebook instances. Regularly review and update IAM policies to remove unnecessary permissions.

## Remediation

Login to AWS console Goto IAM Services Click on 'Policies' in left hand panel Search for the Policy for which the Alert is generated and click on it Under Permissions tab, click on Edit policy Under the Visual editor, for each of the 'SageMaker' Service, click to expand and perform following. 6.a. Click to expand 'Request conditions' 6.b. Under the 'Source IP', remove the row with the entry '0.0.0.0/0' or '::/0'. Add condition with restrictive IP ranges. Click on Review policy and Save changes.
