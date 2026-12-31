# AWS IAM policy overly permissive to Lambda service
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000675
FType: AWS IAM policy overly permissive to Lambda service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-policy-overly-permissive-to-lambda-service

## Description

Overly permissive IAM policies granting excessive access to AWS Lambda functions pose a significant security risk. These misconfigurations can allow unauthorized access and execution of Lambda functions, potentially leading to data breaches, service disruptions, and financial losses. AWS Lambda's serverless architecture relies on IAM roles for authorization. Granting excessive 'lambda:InvokeFunction' permissions without sufficient restrictions enables attackers to execute any Lambda function, regardless of its intended purpose. Malicious actors could leverage this to deploy malware, exfiltrate data, or disrupt services. Failure to adhere to the principle of least privilege significantly increases the attack surface. The impact of this misconfiguration could be catastrophic, ranging from unauthorized data access and modification to complete system compromise. Implementing least privilege ensures only necessary permissions are granted to Lambda functions, minimizing the potential damage from a compromise. Restricting access to specific functions and resources greatly reduces the blast radius of a successful attack. Mitigation involves implementing strong IAM policies following the principle of least privilege. Each Lambda function should have a dedicated IAM role with only the necessary permissions to access specific resources. Regularly review and audit IAM policies to identify and remediate overly permissive configurations.

## Remediation

Manual steps: AWS IAM Policy - Manual remediation steps: Log in to the AWS Console Navigate to the 'IAM' service Click on the 'Policies' in left hand panel and Click on the reported IAM policy Under Permissions tab, Change the element of the policy document to be more restrictive so that it only allows restricted Lambda permissions on selected resources instead of wildcards (Lambda:* and Resource:*) OR Put condition statement with least privilege access.
