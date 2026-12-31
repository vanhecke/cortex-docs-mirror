# Denial of Service (DoS) risk due to publicly exposed and vulnerable AWS Lambda function [Java Spring Framework, CVE-2021-22119]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001225
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable AWS Lambda function [Java Spring Framework, CVE-2021-22119]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-aws-lambda-function-java

## Description

Publicly accessible AWS Lambda functions employing the Java Spring Framework and vulnerable to CVE-2021-22119 pose a significant Denial of Service (DoS) risk. Attackers can exploit this vulnerability to exhaust resources, causing service disruptions. Malicious actors could leverage the publicly exposed Lambda function's vulnerability by sending crafted requests that trigger the CVE-2021-22119 flaw. This could lead to resource exhaustion, resulting in application unavailability and impacting service performance. Mitigation involves patching the vulnerable Java Spring Framework component within the Lambda function to address CVE-2021-22119. Restricting access to the Lambda function by configuring appropriate IAM roles and network policies is crucial to prevent unauthorized access. Immediately patch the Lambda function to remediate CVE-2021-22119. Ensure the Lambda function's access is appropriately restricted using IAM roles and network security policies, preventing public access. Regular security scanning and vulnerability management practices are essential.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22119 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22119
