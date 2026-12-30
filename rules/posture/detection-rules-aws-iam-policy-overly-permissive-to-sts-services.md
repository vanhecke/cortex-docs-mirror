# AWS IAM policy overly permissive to STS services

ID: posture/detection-rules-aws-iam-policy-overly-permissive-to-sts-services
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Overly permissive IAM policies granting excessive access to AWS STS services pose a significant security risk. These policies may allow unauthorized users or processes to assume roles with excessive privileges, potentially leading to data breaches or account compromise. AWS STS provides temporary security credentials, enabling access to various AWS services. A misconfiguration allowing broad STS access grants attackers the ability to escalate privileges and gain control of sensitive resources. Without least privilege principles, attackers can leverage assumed roles to perform actions far beyond their intended scope, resulting in significant damage. The impact of this misconfiguration includes unauthorized access to sensitive data, resource modification or deletion, and potential complete account takeover. Strict adherence to least privilege ensures that only necessary STS actions are permitted, limiting the impact of potential compromises. This minimizes the attack surface and prevents lateral movement within the environment. Mitigate this risk by regularly reviewing IAM policies. Ensure policies grant only the necessary ‘sts:AssumeRole’ permissions for specific roles and resources. Implement strong monitoring and alerting for unusual STS activity, and utilize automated tools to identify and remediate overly permissive policies.

## Response

Log in to the AWS Console Navigate to the 'IAM' service Click on the 'Policies' in left hand panel and Click on the reported IAM policy Under Permissions tab, Change the element of the policy document to be more restrictive so that it only allows restricted STS permissions on selected resources instead of wildcards (sts:* and Resource:*) OR Put condition statement with least privilege access.
