# Alibaba Cloud RAM policy allows full administrative privileges
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_RAM_POLICY
Clouds: ALIBABA_CLOUD
FID: 60000368
FType: Alibaba Cloud RAM policy allows full administrative privileges
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ram-policy-allows-full-administrative-privileges

## Description

Unrestricted administrative privileges assigned via Alibaba Cloud Resource Access Management (RAM) policies pose a significant security risk. These policies grant complete control over Alibaba Cloud resources to users, groups, or roles. RAM policies define access control for Alibaba Cloud resources. Granting full administrative privileges, rather than least privilege access, significantly increases the attack surface. A compromised account with such broad permissions could lead to data breaches, unauthorized resource modification, or complete account takeover. This undermines the principle of least privilege and exposes the organization to substantial risk. The impact of this misconfiguration could be catastrophic, leading to data loss, service disruptions, financial losses, and reputational damage. Restricting permissions to only what is absolutely necessary minimizes the potential impact of a compromised account. Least privilege access ensures that even if an account is compromised, the attacker's actions are limited. To mitigate this risk, implement the principle of least privilege. Instead of granting 'AlibabaCloudFullAccess' or similar broad permissions, create granular RAM policies that grant only the necessary permissions for specific tasks. Regularly review and update these policies to remove unnecessary privileges and ensure they align with current needs. Use role-based access control (RBAC) to manage permissions effectively.

## Remediation

Log in to Alibaba Cloud Portal Go to Resource Access Management In the left-side navigation pane, click 'Policies' Click on the reported RAM policy In the 'Grants' tab, under 'Actions' column click on 'Revoke Permission' for all Users/Roles/Groups attached to the policy Click on 'Delete Policy' In 'Delete Policy' popup window, fill in 'Enter policy name to confirm.' field Click on 'Delete Policy' to delete the reported policy
