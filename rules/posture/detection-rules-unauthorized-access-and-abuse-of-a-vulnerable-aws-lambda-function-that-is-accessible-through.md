# Unauthorized access and abuse of a vulnerable AWS Lambda function that is accessible through resource based policies
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001008
FType: Unauthorized access and abuse of a vulnerable AWS Lambda function that is accessible through resource based policies
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-access-and-abuse-of-a-vulnerable-aws-lambda-function-that-is-accessible-through

## Description

Improperly configured resource-based policies on AWS Lambda functions allow unauthorized access, potentially leading to data breaches and service disruptions. Attackers could exploit publicly accessible Lambda functions with known vulnerabilities to execute malicious code, gaining control of the function and potentially the underlying infrastructure. This compromises confidentiality, integrity, and availability. Exploitation involves identifying vulnerable Lambda functions with permissive 'awslambda:InvokeFunction' permissions in their resource policies. Attackers can then leverage publicly available exploit tools or manually craft requests to trigger the vulnerable function. Successful exploitation grants the attacker the same permissions as the function's execution role, allowing various malicious actions, such as data exfiltration, account takeover, or denial-of-service attacks. Mitigate this risk by implementing the principle of least privilege. Restrict 'awslambda:InvokeFunction' permissions in resource-based policies to only trusted principals or services. Regularly review and update Lambda function permissions to ensure they align with current security requirements. This minimizes the attack surface and reduces the impact of successful exploits. Immediately revoke overly permissive 'awslambda:InvokeFunction' permissions in affected Lambda function resource policies. Implement automated vulnerability scanning and patching processes for Lambda functions. Regularly audit and review IAM policies for least privilege to prevent future misconfigurations.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
