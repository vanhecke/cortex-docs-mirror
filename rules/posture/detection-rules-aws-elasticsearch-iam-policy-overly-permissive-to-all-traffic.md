# AWS Elasticsearch IAM policy overly permissive to all traffic
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000027
FType: AWS Elasticsearch IAM policy overly permissive to all traffic
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticsearch-iam-policy-overly-permissive-to-all-traffic

## Description

Overly permissive IAM policies for AWS Elasticsearch domains allow unauthorized access to sensitive data. This misconfiguration exposes the Elasticsearch domain to attacks from untrusted IPs, potentially leading to data breaches or unauthorized modifications. The AWS Elasticsearch service allows creation of domains accessible via various network configurations. However, granting unrestricted access via overly permissive IAM policies eliminates inherent security controls. Without proper access restrictions, malicious actors can exploit this misconfiguration to gain unauthorized access, exfiltrating sensitive information or manipulating data. The impact of this misconfiguration is severe, ranging from data breaches and financial loss to reputational damage and regulatory penalties. Restricting access to authorized users and applications only ensures data confidentiality and integrity, mitigating the risk of unauthorized access and exploitation. To mitigate this risk, implement least privilege access control for all IAM policies associated with Elasticsearch domains. Use specific IP address ranges and IAM roles with only necessary permissions to restrict access. Regularly review and audit IAM policies for unnecessary permissions and promptly revoke access for unused or outdated credentials.

## Remediation

Log in to AWS console Goto the IAM Services Click on 'Policies' in the left-hand panel Search for the Policy for which the Alert is generated and click on it Under the Permissions tab, click on Edit policy Under the Visual editor, for each of the 'Elasticsearch Service', click to expand and perform following. 6.a. Click to expand 'Request conditions' 6.b. Under the 'Source IP', remove the row with the entry '0.0.0.0/0' or '::/0'. Add condition with restrictive IP ranges. Click on Review policy and Save changes.
