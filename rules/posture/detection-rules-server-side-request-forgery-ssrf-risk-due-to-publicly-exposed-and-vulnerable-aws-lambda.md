# Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable AWS Lambda function [Node.js, CVE-2020-28168]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001217
FType: Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable AWS Lambda function [Node.js, CVE-2020-28168]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/server-side-request-forgery-ssrf-risk-due-to-publicly-exposed-and-vulnerable-aws-lambda

## Description

Publicly accessible AWS Lambda functions written in Node.js and vulnerable to CVE-2020-28168 pose a significant Server-Side Request Forgery (SSRF) risk. An attacker could exploit this vulnerability to make the Lambda function issue HTTP requests to arbitrary domains, potentially accessing internal systems or exfiltrating sensitive data. Attackers might leverage this vulnerability by crafting malicious requests to the exposed Lambda function. Successful exploitation allows the attacker to perform actions such as accessing internal resources, performing unauthorized data retrieval, or launching further attacks against other systems. This compromises the confidentiality, integrity, and availability of the targeted resources. Mitigation involves updating the Node.js runtime environment to a patched version that addresses CVE-2020-28168. Restricting access to the Lambda function by configuring appropriate IAM permissions, such as limiting the 'lambda:InvokeFunction' permission to authorized principals only, is crucial. Regular security patching and vulnerability scanning are essential best practices. Immediately update the Node.js runtime to the patched version. Enforce least privilege access control for the Lambda function by restricting the 'lambda:InvokeFunction' permission to only authorized entities. Implement robust input validation and sanitization to prevent malicious requests from being processed.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [VULNERABILITY] Identify and access the reported resource affected by CVE-2020-28168 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2020-28168
