# Denial of Service (DoS) risk due to publicly exposed and vulnerable AWS Lambda function [Python, CVE-2021-20270]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001219
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable AWS Lambda function [Python, CVE-2021-20270]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-aws-lambda-function-python

## Description

Publicly accessible AWS Lambda functions employing vulnerable Python code (CVE-2021-20270) pose a significant Denial of Service (DoS) risk. Attackers can exploit this vulnerability to exhaust resources, rendering the function and potentially dependent services unavailable. Malicious actors could leverage the public exposure to send crafted requests exploiting CVE-2021-20270. This results in resource exhaustion, leading to a service disruption and potential business impact. The severity is amplified by the public accessibility, simplifying exploitation. Mitigation involves patching the Lambda function with the appropriate security updates to address CVE-2021-20270. Restricting access to the Lambda function using IAM roles and policies, ensuring only authorized entities can invoke it, is crucial. This limits the attack surface and prevents unauthorized access. Immediately update the Lambda function's code to the latest version. Implement strict access control using 'lambda:InvokeFunction' permissions, granting access only to trusted entities. Regularly scan for and remediate vulnerabilities in your Lambda functions to prevent future issues.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-20270 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-20270
