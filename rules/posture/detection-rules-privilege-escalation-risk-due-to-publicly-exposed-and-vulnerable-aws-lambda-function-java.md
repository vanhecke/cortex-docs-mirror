# Privilege escalation risk due to publicly exposed and vulnerable AWS Lambda function [Java Spring Framework, CVE-2021-22118]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001223
FType: Privilege escalation risk due to publicly exposed and vulnerable AWS Lambda function [Java Spring Framework, CVE-2021-22118]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-aws-lambda-function-java

## Description

Publicly accessible AWS Lambda functions with the Java Spring Framework vulnerability (CVE-2021-22118) pose a significant privilege escalation risk. Attackers could exploit this attack path by leveraging the publicly exposed Lambda function's vulnerability. Successful exploitation allows attackers to gain elevated privileges within the AWS environment, potentially leading to unauthorized data access, modification, or deletion. This risk is amplified by the public accessibility of the Lambda function, eliminating the need for initial system compromise. Mitigation involves immediately patching the CVE-2021-22118 vulnerability in the Java Spring Framework within the Lambda function. Restricting network access to the Lambda function, configuring appropriate network policies and IAM roles with least privilege access principle is crucial to limit potential impact. To prevent future occurrences, implement robust security testing for all Lambda functions before deployment. Regularly update dependencies and apply security patches promptly. Enforce least privilege access for all Lambda functions and review network access configurations frequently.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22118 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22118
