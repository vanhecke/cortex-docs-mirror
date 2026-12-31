# AWS VPC gateway endpoint policy is overly permissive
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_VPC_ENDPOINT
Clouds: AWS
FID: 60000569
FType: AWS VPC gateway endpoint policy is overly permissive
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-vpc-gateway-endpoint-policy-is-overly-permissive

## Description

Overly permissive AWS VPC gateway endpoint policies enable unauthorized access to resources within a VPC. These policies, granting '*' access to principals, allow any IAM user or service across all AWS accounts to access the endpoint. VPC gateway endpoints provide private connectivity to AWS services. A misconfigured access policy, specifically when the 'Principal' is set to '*', bypasses intended access controls. Attackers could exploit this to gain unauthorized access to sensitive data hosted within the VPC, potentially leading to data breaches or account compromise. The impact of this misconfiguration includes data exfiltration, unauthorized resource modification, and service disruption. Restricting access to only necessary IAM users and services through a least-privilege approach ensures only authorized entities can interact with the endpoint, enhancing security posture. Mitigation involves implementing least privilege access control. Review and refine the VPC endpoint policy to specify exact IAM users, roles, or AWS services permitted access. Regularly update these policies to reflect evolving security requirements and eliminate unnecessary permissions.

## Remediation

Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to the VPC dashboard Go to 'Endpoints', from the left panel VIRTUAL PRIVATE CLOUD section Select the reported VPC endpoint On the 'Actions' drop-down button, click on the 'Manage policy' On the 'Edit Policy' page, Choose 'Custom' policy Then add policy, without the 'Everyone' grantee (i.e. '' or 'AWS': '') from the Principal element value with an AWS account ID (e.g. '123456789'), an AWS account ARN (e.g. 'arn:aws:iam::123456789:root') or an IAM user ARN (e.g. 'arn:aws:iam::123456789:user/vpce-admin'). Add a Condition clause to the policy statement to filter the endpoint access to specific entities. Click on 'Save'
