# Remote Code Execution (RCE) risk due to publicly exposed and vulnerable AWS Lambda function [Node.js, CVE-2021-21315]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001216
FType: Remote Code Execution (RCE) risk due to publicly exposed and vulnerable AWS Lambda function [Node.js, CVE-2021-21315]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-publicly-exposed-and-vulnerable-aws-lambda-function

## Description

Publicly accessible AWS Lambda functions employing vulnerable Node.js code (CVE-2021-21315) risk remote code execution (RCE). Attackers can exploit this vulnerability to execute arbitrary commands on the underlying system. Malicious actors could leverage this weakness by sending crafted input to the exposed Lambda function. Successful exploitation grants the attacker complete control, potentially leading to data breaches, system compromise, and service disruption. Mitigation involves immediately patching the Node.js runtime environment within the Lambda function to address CVE-2021-21315. Restricting access to the Lambda function using appropriate IAM roles and policies, and ensuring only authorized users or services can invoke it, is crucial. To prevent future occurrences, regularly update Lambda function dependencies, implement rigorous input validation, and employ least privilege access controls. Immediately revoke ‘lambda:InvokeFunction’ permission from any unnecessary entities.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-21315 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-21315
