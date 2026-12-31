# Remote code execution risk due to publicly exposed and vulnerable AWS Lambda function [Apache, CVE-2022-42889]
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001230
FType: Remote code execution risk due to publicly exposed and vulnerable AWS Lambda function [Apache, CVE-2022-42889]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-lambda-function-apache

## Description

Publicly accessible AWS Lambda functions with the Apache vulnerability CVE-2022-42889 pose a significant remote code execution risk. Attackers can exploit this vulnerability to execute arbitrary code on the function, potentially gaining unauthorized access to sensitive data or system resources. Exploitation involves identifying publicly exposed Lambda functions and leveraging the CVE-2022-42889 vulnerability in the Apache component. Successful exploitation grants attackers complete control, enabling data breaches, system compromise, or malicious code execution. This risk is heightened by the public accessibility of the Lambda function, eliminating any network-based access control. Mitigation involves immediately patching the Apache component within the Lambda function to address CVE-2022-42889. Restricting public access to the Lambda function, through appropriate configuration of IAM roles and policies granting only necessary 'lambda:InvokeFunction' permission to authorized entities, is crucial. To prevent this, ensure all Lambda functions are properly secured. Immediately patch the vulnerability and configure strict access controls. Regularly scan for vulnerabilities and review lambda permissions granted.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-42889 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-42889
