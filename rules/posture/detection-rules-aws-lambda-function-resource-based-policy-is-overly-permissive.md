# AWS Lambda Function resource-based policy is overly permissive
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60000683
FType: AWS Lambda Function resource-based policy is overly permissive
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lambda-function-resource-based-policy-is-overly-permissive

## Description

Overly permissive resource-based policies on AWS Lambda functions allow unauthorized access, enabling attackers to exploit the function and potentially move laterally within the AWS account. This misconfiguration exposes the function to attacks from untrusted IP addresses or compromised entities. AWS Lambda functions rely on resource-based policies to control access. A misconfigured policy granting excessive permissions, or allowing access from any source ('*'), creates a significant security risk. Attackers could invoke the function without authorization, potentially executing malicious code or accessing sensitive data. The impact of this misconfiguration could range from data breaches and unauthorized access to complete account compromise. Least privilege access policies are crucial for limiting the blast radius of a compromise, ensuring that even if a function is compromised, the attacker's actions are restricted. Restricting access to only necessary principals minimizes the potential damage. To mitigate this, implement least privilege policies for all Lambda functions. Specifically, explicitly define the allowed principals ('IAM roles' or 'users') and actions ('lambda:InvokeFunction') in the resource-based policy. Regularly review and update policies, removing unnecessary permissions and ensuring only trusted entities have access. Restrict access to specific IP addresses when feasible.

## Remediation

To modify permission from AWS Lambda Function resource-based policy Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to AWS Lambda Dashboard Click on the 'Functions' (Left panel) Select the lambda function on which the alert is generated Go to Configuration tab Select Permissions Scroll to the 'Resource-based policy' area For each policy statement, use fine-grained and restrictive permissions instead of using wildcards (Lambda:* and Resource:*) OR add in appropriate conditions with least privilege access. Click on 'Edit' button to modify the statement When you finish configuring the statement, choose 'Save'. To remove permission from AWS Lambda Function resource-based policy Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to AWS Lambda Dashboard Click on the 'Functions' (Left panel) Select the lambda function on which the alert is generated Go to Configuration tab Select Permissions Scroll to the 'Resource-based policy' area Click on 'Delete' button to modify the statement In Delete statement dialog box, click on 'Delete' button.
