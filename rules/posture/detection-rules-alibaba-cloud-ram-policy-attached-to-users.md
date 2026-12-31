# Alibaba Cloud RAM policy attached to users
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_RAM_USER
Clouds: ALIBABA_CLOUD
FID: 60000367
FType: Alibaba Cloud RAM policy attached to users
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ram-policy-attached-to-users

## Description

Unnecessarily permissive Alibaba Cloud RAM policies attached to individual users create a significant security risk. These policies grant excessive privileges directly to users, increasing the blast radius of a compromised account. Alibaba Cloud's Resource Access Management (RAM) allows granular control over resource access. Attaching policies directly to users, rather than groups or roles, bypasses the inherent access control offered by grouping users with similar roles. This misconfiguration increases the attack surface and makes it harder to manage access permissions effectively. A compromised user account with overly permissive policies can lead to unauthorized data access, modification, or deletion, resulting in a data breach. The impact of this misconfiguration is the potential for unauthorized access to sensitive Alibaba Cloud resources. Following the best practice of applying policies to groups and roles provides centralized management and simplifies the process of revoking or modifying access for multiple users simultaneously. It limits the impact of a single compromised account and enhances overall security posture. To mitigate this, implement a least privilege model by assigning RAM policies to groups or roles instead of individual users. Regularly review and audit existing RAM policies attached to users to identify and remove unnecessary permissions. Ensure that users only have the minimum privileges required to perform their job functions.

## Remediation

Manual steps: Alibaba RAM User - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management In the left-side navigation pane, click 'Users' Click on the reported RAM user Under the 'Permissions' tab, In 'Individual' sub-tab Click on 'Remove Permission' for user reported, On 'Remove Permission' popup window, Click on 'OK' If a group with a similar policy already exists, put the user in that group. If such a group does not exist, create a new group with relevant policy and assign the user to the group.
