# Remote code execution (RCE) risk due to a publicly exposed (via resource based policies) AWS Lambda Function with Spring4Shell vulnerability
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001061
FType: Remote code execution (RCE) risk due to a publicly exposed (via resource based policies) AWS Lambda Function with Spring4Shell vulnerability
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-a-publicly-exposed-via-resource-based-policies-aws

## Description

Publicly accessible AWS Lambda functions with the Spring4Shell vulnerability (CVE-2022-22965 and CVE-2022-22963) pose a significant remote code execution (RCE) risk. Exploitation could lead to complete system compromise. Attackers could leverage the publicly exposed Lambda function's Spring4Shell vulnerability to execute arbitrary code. This allows them to gain unauthorized access, steal data, or disrupt operations, resulting in significant data breaches and service disruptions. Mitigation involves restricting access to the Lambda function. Employ least privilege principle by using resource-based policies to limit 'lambda:InvokeFunction' permission to only trusted entities or services. Regularly patch the Lambda function's runtime environment to address known vulnerabilities. Immediately revoke 'lambda:InvokeFunction' permission from any unnecessary principals. Implement robust access controls, and continuously monitor for suspicious activity. Prioritize patching the Spring4Shell vulnerability in the Lambda function's runtime.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-22963 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-22963 https://nvd.nist.gov/vuln/detail/CVE-2022-22965
