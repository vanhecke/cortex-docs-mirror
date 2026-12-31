# AWS Network ACL is not in use
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_NETWORK_ACL
Clouds: AWS
FID: 60000623
FType: AWS Network ACL is not in use
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-network-acl-is-not-in-use

## Description

AWS Network Access Control Lists (NACLs) left unused pose a significant security risk by potentially allowing unauthorized network access. Unassigned NACLs might become inadvertently linked to subnets, bypassing intended security controls. Network ACLs act as firewalls for VPC subnets, filtering inbound and outbound traffic. Failing to assign and configure NACLs appropriately leaves subnets vulnerable to attacks from untrusted IPs or internal threats. This misconfiguration can result in data breaches, unauthorized access to resources, and denial-of-service attacks. The impact of this misconfiguration is widespread, including compromised data, service disruptions, and potential regulatory non-compliance. Employing NACLs correctly ensures only authorized traffic reaches subnets, improving overall network security and reducing the attack surface. To mitigate this risk, regularly review all NACLs. Ensure each subnet has an assigned and appropriately configured NACL with clearly defined rules. Remove any unused NACLs. Regularly audit NACL rules for effectiveness and eliminate unnecessary permissions.

## Remediation

Manual steps: EC2 Network ACL - Manual remediation steps: To attach an AWS Network Access Control List (NACL) to a subnet, follow these steps: Sign into the AWS console and navigate to the Amazon VPC console. In the navigation pane, choose 'Network ACLs' under the 'Security' section. Select the NACL that you want to attach to a subnet. Choose the 'Actions' button, then select 'Edit subnet associations'. In the 'Edit subnet associations' dialogue box, select the subnet(s) that you want to associate with the NACL. Choose 'Save' to apply the changes. To delete a non-default AWS Network Access Control List (NACL), follow these steps: Sign into the AWS console and navigate to the Amazon VPC console. In the navigation pane, choose 'Network ACLs' under the 'Security' section. Select the NACL that you want to delete. Choose the 'Actions' button, then select 'Delete network ACL'. Confirm the deletion when prompted.
