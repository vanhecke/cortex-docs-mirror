# AWS IAM policy is overly permissive to all traffic via condition clause
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000564
FType: AWS IAM policy is overly permissive to all traffic via condition clause
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-policy-is-overly-permissive-to-all-traffic-via-condition-clause

## Description

Overly permissive AWS IAM policies using condition clauses allow all traffic, increasing the risk of unauthorized access and data breaches. These policies, containing conditions like 0.0.0.0/0 or ::/0, grant unrestricted access to resources associated with the policy, bypassing intended access controls. The IAM service's policy functionality allows defining fine-grained access control, but misconfiguration by using overly broad conditions negates this security feature. Untrusted IPs can freely access resources, leading to data exfiltration, unauthorized modifications, or complete system compromise. Attackers could exploit this to gain elevated privileges or deploy malicious code. The impact of this misconfiguration is significant, potentially exposing sensitive data and compromising the entire cloud environment. Maintaining least privilege principles is crucial; each IAM policy should only grant the absolute minimum permissions required for its intended function. This significantly reduces the potential blast radius of a compromised account or credential. Remediate this by replacing overly permissive conditions with more restrictive ones. Specify allowed IP addresses or CIDR blocks explicitly. Regularly review and refine IAM policies to ensure they adhere to the principle of least privilege.

## Remediation

Log in to the AWS Console Navigate to the IAM dashboard Click on 'Policies' in left hand panel Search for the Policy for which the alert is generated and click on it. Under the Permissions tab, click on Edit policy Under the Visual editor, click to expand and perform following; Click to expand 'Request conditions' Under the 'Source IP', remove the row with the entry '0.0.0.0/0' or '::/0'. Add condition with restrictive IP ranges. Click on Review policy and Save changes.
