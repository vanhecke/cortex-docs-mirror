# AWS Lambda IAM policy overly permissive to all traffic
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000676
FType: AWS Lambda IAM policy overly permissive to all traffic
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lambda-iam-policy-overly-permissive-to-all-traffic

## Description

AWS Lambda functions with overly permissive IAM policies allow unauthorized access to resources. This misconfiguration exposes sensitive data and functionalities to malicious actors. Lambda functions operate with the permissions granted via their IAM roles. Overly permissive policies without restrictions, enable attackers to exploit the function's capabilities. This could lead to data breaches, unauthorized resource modification, or even complete server compromise. The impact of this misconfiguration includes data leakage, service disruption, and potential financial loss. Restricting access to only necessary resources minimizes the potential blast radius of a compromise. Employing the principle of least privilege strengthens security posture. Mitigate this risk by implementing granular IAM permissions. Define specific policies granting only the necessary 'actions' and 'resources' to each Lambda function. Regularly review and audit IAM policies to remove unnecessary permissions and ensure alignment with least privilege principles.

## Remediation

Login to AWS console Goto IAM Services Click on 'Policies' in left hand panel Search for the Policy for which the Alert is generated and click on it Under Permissions tab, click on Edit policy Under the Visual editor, for each of the 'lambda' Service, click to expand and perform following. 6.a. Click to expand 'Request conditions' 6.b. Under the 'Source IP', remove the row with the entry '0.0.0.0/0' or '::/0'. Add condition with restrictive IP ranges. Click on Review policy and Save changes
