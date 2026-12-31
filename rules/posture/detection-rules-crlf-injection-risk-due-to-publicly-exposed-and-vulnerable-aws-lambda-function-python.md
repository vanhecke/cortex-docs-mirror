# CRLF Injection risk due to publicly exposed and vulnerable AWS Lambda function [Python, CVE-2020-26137]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001218
FType: CRLF Injection risk due to publicly exposed and vulnerable AWS Lambda function [Python, CVE-2020-26137]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/crlf-injection-risk-due-to-publicly-exposed-and-vulnerable-aws-lambda-function-python

## Description

Publicly accessible AWS Lambda functions written in Python and vulnerable to CRLF injection (CVE-2020-26137) pose a significant security risk. Attackers could exploit this attack path to inject malicious code, potentially leading to data breaches or unauthorized access. Attackers can leverage the public accessibility of the Lambda function to send crafted requests containing CRLF sequences. This allows them to manipulate HTTP headers, potentially redirecting traffic or executing arbitrary commands within the Lambda function's execution environment. Successful exploitation could result in data exfiltration, account compromise, or server-side request forgery. Mitigation involves immediately restricting access to the Lambda function. Configure appropriate network policies and IAM roles to limit access only to authorized sources and users. Implement robust input validation and sanitization within the Lambda function's code to prevent CRLF injection. Updating the function's code to address CVE-2020-26137 is also crucial. To prevent future occurrences, regularly scan for publicly exposed Lambda functions and implement automated security testing. Adopt a least privilege approach for IAM roles and network access control lists. Promptly patch vulnerabilities and enforce secure coding practices, including comprehensive input validation, to reduce the attack surface.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [VULNERABILITY] Identify and access the reported resource affected by CVE-2020-26137 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2020-26137
