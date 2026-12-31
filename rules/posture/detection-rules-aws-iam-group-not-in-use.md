# AWS IAM group not in use
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_GROUP
Clouds: AWS
FID: 60000624
FType: AWS IAM group not in use
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-group-not-in-use

## Description

Unused AWS IAM groups represent a security risk. These groups, even without assigned users, might retain permissions, potentially enabling unauthorized access to AWS resources. IAM groups streamline user management by grouping users with shared permissions. However, inactive groups with attached permissions present a significant misconfiguration. An attacker might exploit this to gain access to sensitive data or services if they obtain control of the group or leverage it for privilege escalation. The impact of this misconfiguration is the potential for unauthorized access to AWS resources and data breaches. Removing unused groups ensures a more secure environment by minimizing the attack surface and preventing accidental or malicious use of attached permissions. Regularly reviewing and removing inactive groups is crucial for maintaining strong security posture. To mitigate this, regularly audit IAM groups. Identify groups without any associated users. Remove any unused groups and ensure that all permissions are properly managed and assigned only to necessary users or groups. Implement a process for regular review and removal of unused resources.

## Remediation

To delete an IAM user group (console) Sign in to the AWS Management Console Navigate to the 'Services' menu and, within the 'Security, Identity, & Compliance' category, choose the 'IAM' service to open the IAM console In the IAM console's navigation pane, select 'User groups' located under the 'Access management' section In the list of user groups, select the check box next to the name of the reported user group to delete. You can use the search box to filter the list of user group name. Choose 'Delete' to delete the group In the confirmation box, If you want to delete user groups, type 'delete' and choose 'Delete'
