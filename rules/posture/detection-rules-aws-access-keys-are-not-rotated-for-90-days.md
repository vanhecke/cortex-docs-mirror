# AWS access keys are not rotated for 90 days
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_CREDENTIAL_REPORT
Clouds: AWS
FID: 60000007
FType: AWS access keys are not rotated for 90 days
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-access-keys-are-not-rotated-for-90-days

## Description

AWS access keys not rotated within 90 days indicate a significant security misconfiguration. Failure to regularly rotate these keys allows attackers to maintain unauthorized access even after a key compromise. AWS Identity and Access Management (IAM) access keys provide authentication for API requests. Prolonged use of access keys increases the window of opportunity for attackers to exploit compromised credentials. If an attacker obtains an access key, they can access resources until the key is rotated, potentially leading to data breaches, service disruptions, and financial loss. The impact of this misconfiguration is extensive, ranging from data exfiltration and unauthorized resource modification to complete account takeover. Regular rotation mitigates this risk by limiting the effective lifespan of any compromised key. Implementing a robust key rotation policy significantly reduces the potential damage from a security incident. To remediate this, enforce a mandatory 90-day rotation policy for all IAM access keys. Utilize automated tools to monitor key ages and trigger rotation alerts.

## Remediation

Manual steps: AWS IAM Credential Report - Manual remediation steps: Sign in to the AWS console and navigate to the 'IAM' service. Click on the user who was reported in the alert. Click on 'Security Credentials' and for each 'Access Key'. Follow the instructions below to rotate the Access Keys that are older than 90 days. https://aws.amazon.com/blogs/security/how-to-rotate-access-keys-for-iam-users/
